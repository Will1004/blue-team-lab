# Détection — accès à la mémoire de LSASS

<span class="badge badge-high">high</span> · Technique : [T1003.001 — LSASS Memory](https://attack.mitre.org/techniques/T1003/001/)

## Le comportement

`lsass.exe` détient les secrets d'authentification de la session Windows (hashes,
tickets Kerberos, parfois mots de passe en clair selon la configuration). Un processus
qui ouvre son espace mémoire avec des droits de **lecture** et **d'interrogation** est
soit un outil d'administration légitime, soit une tentative d'extraction d'identifiants.

On ne détecte donc pas un outil : on détecte **un accès mémoire anormal à LSASS**.

## Sources de logs nécessaires

| Source | Événement | Ce qu'on obtient |
| --- | --- | --- |
| Sysmon | Event ID 10 (`ProcessAccess`) | Processus source, cible, `GrantedAccess`, appelant |
| Sécurité Windows | 4656 / 4663 | Accès à un objet noyau (si audit objet activé) |
| EDR | Télémétrie `process_access` | Équivalent Sysmon, avec réputation du binaire |

Sans Sysmon 10 ni équivalent EDR, la détection est **aveugle** : l'audit objet de
Windows est trop bavard et trop coûteux à activer sur toute la flotte.

## Logique de la règle

1. **Cible** — `TargetImage` se termine par `\lsass.exe`.
2. **Droits** — `GrantedAccess` parmi les combinaisons typiques d'une lecture mémoire
   (`0x1010`, `0x1410`, `0x143a`, `0x1fffff`).
3. **Exclusions** — processus connus pour lire la mémoire sans intention malveillante.

```yaml
detection:
  selection_target:
    TargetImage|endswith: '\lsass.exe'
  selection_rights:
    GrantedAccess:
      - '0x1010'
      - '0x1410'
      - '0x143a'
      - '0x1fffff'
  filter_known_tools:
    SourceImage|endswith:
      - '\taskmgr.exe'
      - '\procexp.exe'
      - '\procexp64.exe'
      - '\wmiprvse.exe'
  condition: selection_target and selection_rights and not filter_known_tools
```

Règle complète et téléchargeable : [`rules/sigma/win_lsass_access.yml`](https://github.com/Will1004/blue-team-lab/blob/main/rules/sigma/win_lsass_access.yml).

## Équivalents plateformes

=== "Sentinel / KQL"

    ```kusto
    DeviceEvents
    | where ActionType == "OpenProcessApiCall"
    | where FileName =~ "lsass.exe"
    | where AdditionalFields has_any ("0x1010", "0x1410", "0x143a", "0x1fffff")
    | project Timestamp, DeviceName, InitiatingProcessFileName,
              InitiatingProcessFolderPath, AdditionalFields
    ```

=== "Splunk / SPL"

    ```spl
    index=sysmon EventCode=10 TargetImage="*\\lsass.exe"
    | rex field=GrantedAccess "(?<ga>0x[0-9a-fA-F]+)"
    | where ga IN ("0x1010","0x1410","0x143a","0x1fffff")
    | table _time, Computer, SourceImage, GrantedAccess
    ```

## Faux positifs connus

- **Agents de sécurité** qui inspectent la mémoire (scan EDR, antivirus).
- **Outils de sauvegarde / supervision** qui lisent l'état des processus.
- **Sessions de debug** d'un administrateur (Visual Studio, WinDbg).
- **`taskmgr.exe`** quand l'utilisateur ouvre l'onglet détails avec élévation.

Traitement recommandé :

1. Exclure uniquement par **chemin complet signé**, jamais par simple nom de fichier.
2. Alerter si un processus **non signé** ou exécuté depuis `%TEMP%`, `%APPDATA%`,
   un partage réseau, ou un binaire fraîchement créé accède à LSASS.
3. Garder une alerte de niveau `medium` pour les cas exclus : ils changent de version,
   et donc de comportement.

## Validation en lab

1. Machine Windows isolée, Sysmon installé avec la configuration SwiftOnSecurity.
2. Générer un accès mémoire contrôlé (outil documenté, hors réseau).
3. Vérifier l'alerte, puis rejouer les cas négatifs (taskmgr, agent EDR).
4. Consigner le taux de faux positifs sur 24 h avant activation en production.

!!! danger "Limite assumée"

    Un attaquant qui utilise un binaire signé, présent sur la machine et déjà exclu,
    passera cette règle. C'est pourquoi elle est complémentaire de la protection
    **Credential Guard** et de la règle ASR « blocage du vol d'identifiants » — voir
    [la baseline Windows](../hardening/windows-baseline.md).
