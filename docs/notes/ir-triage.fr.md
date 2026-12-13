# Cheatsheet — les 15 premières minutes d'un triage

Objectif : transformer une alerte en **décision** (faux positif, incident confirmé,
escalade) sans détruire de preuve.

## Minute 0–3 : cadrer

- [ ] Noter : heure de l'alerte, source (SIEM/EDR/mail), règle déclenchée, sévérité.
- [ ] Identifier l'actif : propriétaire, criticité, données hébergées.
- [ ] Vérifier si l'alerte est **déjà connue** (ticket existant, exception documentée).
- [ ] Annoncer dans le canal d'incident : « je prends, je reviens dans 15 min ».

## Minute 3–8 : observer sans toucher

```powershell
# Windows — contexte processus (lecture seule)
Get-CimInstance Win32_Process |
  Where-Object { $_.Name -match 'powershell|cmd|wscript|mshta|rundll32' } |
  Select-Object ProcessId, ParentProcessId, Name, CommandLine, CreationDate

# Connexions réseau actives
Get-NetTCPConnection -State Established |
  Select-Object LocalPort, RemoteAddress, RemotePort, OwningProcess

# Persistance rapide
Get-CimInstance Win32_StartupCommand | Select-Object Name, Command, Location
```

```bash
# Linux — processus et connexions
ps -eo pid,ppid,user,etime,cmd --sort=-etime | head -30
ss -tupn state established
crontab -l; systemctl list-timers --all
```

**Ne pas** : supprimer un fichier, redémarrer la machine, vider un journal, lancer un
scan antivirus complet sur la machine avant d'avoir exporté les artefacts volatils.

## Minute 8–12 : corréler

=== "Sentinel / KQL"

    ```kusto
    DeviceProcessEvents
    | where Timestamp > ago(24h)
    | where DeviceName == "HOST-01"
    | where InitiatingProcessFileName in~ ("winword.exe","excel.exe","outlook.exe")
    | where FileName in~ ("powershell.exe","cmd.exe","mshta.exe","rundll32.exe")
    | project Timestamp, FileName, ProcessCommandLine, InitiatingProcessFileName
    ```

=== "Splunk / SPL"

    ```spl
    index=endpoint host=HOST-01 earliest=-24h
    (Image="*\\powershell.exe" OR Image="*\\cmd.exe")
    | stats count by ParentImage, Image, CommandLine
    | sort -count
    ```

Questions à poser aux données :

1. Ce processus est-il **habituel** sur cet hôte ? (baseline 30 jours)
2. Le parent est-il cohérent ? (Office → `powershell` = anormal)
3. Y a-t-il **latéralité** ? (mêmes artefacts sur d'autres hôtes)
4. Y a-t-il **exfiltration** ? (volume sortant inhabituel, DNS longue queue)

## Minute 12–15 : décider

| Constat | Décision |
| --- | --- |
| Artefact attendu, documenté, signé | Faux positif → documenter, ajuster la règle |
| Artefact inconnu, non signé, persistance | Incident → isolation réseau, escalade |
| Doute | Traiter comme un incident, garder la preuve, escalader |

## Préserver les preuves

```powershell
# Export d'artefacts volatils avant toute remédiation
$out = "C:\IR\HOST-01_$(Get-Date -Format yyyyMMdd-HHmm)"
New-Item -ItemType Directory -Path $out -Force | Out-Null
Get-Process | Export-Csv "$out\processes.csv" -NoTypeInformation
Get-NetTCPConnection | Export-Csv "$out\net.csv" -NoTypeInformation
Get-WinEvent -LogName Security -MaxEvents 5000 |
  Export-Csv "$out\security.csv" -NoTypeInformation
Get-ChildItem "$env:TEMP" -Recurse -File -ErrorAction SilentlyContinue |
  Select-Object FullName, Length, LastWriteTime |
  Export-Csv "$out\temp.csv" -NoTypeInformation
```

Calculer les hashes des binaires suspects, pas des images mémoire complètes :

```powershell
Get-FileHash "C:\path\suspect.exe" -Algorithm SHA256
```

## Ce qui fait échouer un triage

- Redémarrer la machine « pour voir » → artefacts volatils perdus.
- Chercher uniquement le nom du malware → l'attaquant l'a renommé.
- Conclure sur un seul hôte → la latéralité est la règle, pas l'exception.
- Oublier de documenter l'heure → chronologie inutilisable en post-mortem.
