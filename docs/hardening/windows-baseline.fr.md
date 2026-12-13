# Baseline Windows — les 12 réglages qui comptent

Objectif : réduire le vol d'identifiants, l'exécution de code et le mouvement latéral
sur un parc Windows 10/11 et Server 2019+. Chaque ligne indique **quoi**, **pourquoi**,
et **comment vérifier**.

!!! warning "À tester avant production"

    Ces réglages ont un coût : compatibilité applicative, charge CPU, journaux plus
    volumineux. Déployez par anneaux (pilote → 10 % → 100 %) et gardez un retour arrière.

## 1. Credential Guard et protection LSA

```powershell
# Protection LSA (LSASS en processus protégé, redémarrage requis)
New-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Control\Lsa' `
  -Name RunAsPPL -PropertyType DWord -Value 1 -Force

# Vérification
Get-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Control\Lsa' RunAsPPL
```

**Pourquoi** : même avec un accès administrateur, extraire les secrets de LSASS devient
très difficile. Casse certains pilotes d'authentification mal écrits.

## 2. Règles ASR (Attack Surface Reduction)

```powershell
$asr = @(
  '9e6c4e1f-7d60-472f-ba1a-a39ef669e4b2', # Bloquer le vol d'identifiants
  'd3e037e1-3eb8-44c8-a917-57927947596d', # Bloquer l'exécution de scripts obscurcis
  'be9ba2d9-53ea-4cdc-84e5-9b1eeee46550', # Bloquer les processus enfants d'Office
  '5beb7efe-fd9a-4556-801d-275e5ffc04cc'  # Bloquer l'exécution de contenu exécutable par mail
)
$asr | ForEach-Object {
  Add-MpPreference -AttackSurfaceReductionRules_Ids $_ `
    -AttackSurfaceReductionRules_Actions Enabled
}
Get-MpPreference | Select-Object -ExpandProperty AttackSurfaceReductionRules_Ids
```

**Pourquoi** : bloque des chaînes d'attaque complètes (macro → processus enfant →
shell) sans signature.

## 3. Antivirus : protection cloud, PUA, falsification

```powershell
Set-MpPreference -MAPSReporting Advanced
Set-MpPreference -SubmitSamplesConsent SendSafeSamples
Set-MpPreference -PUAProtection Enabled
```

La **protection contre la falsification** (tamper protection) s'active depuis le portail
de gestion, pas en ligne de commande : c'est volontaire.

## 4. Chiffrement des postes

BitLocker avec TPM + code PIN ou mot de passe de démarrage sur les portables.
Vérification :

```powershell
Get-BitLockerVolume | Select-Object MountPoint, VolumeStatus, ProtectionStatus
```

## 5. LAPS (mots de passe administrateur locaux)

```powershell
# Windows LAPS intégré (Windows 11 / Server 2022+)
Get-CimInstance -ClassName Win32_OperatingSystem | Select-Object Version
Get-LapsAADPassword | Select-Object DeviceName, AccountName
```

**Pourquoi** : supprime le mot de passe local identique sur tout le parc, donc le
mouvement latéral par `admin/motdepasse`.

## 6. SMB : signature obligatoire et SMBv1 désactivé

```powershell
Set-SmbServerConfiguration -RequireSecuritySignature $true -EnableSMB1Protocol $false -Force
Get-SmbServerConfiguration | Select-Object RequireSecuritySignature, EnableSMB1Protocol
```

**Pourquoi** : bloque le relais NTLM et les échanges SMBv1 non signés.

## 7. Journalisation PowerShell

```powershell
$k = 'HKLM:\SOFTWARE\Policies\Microsoft\Windows\PowerShell\ScriptBlockLogging'
New-Item $k -Force | Out-Null
New-ItemProperty $k -Name EnableScriptBlockLogging -PropertyType DWord -Value 1 -Force

$m = 'HKLM:\SOFTWARE\Policies\Microsoft\Windows\PowerShell\ModuleLogging'
New-Item $m -Force | Out-Null
New-ItemProperty $m -Name EnableModuleLogging -PropertyType DWord -Value 1 -Force
New-ItemProperty $m -Name ModuleNames -PropertyType String[] -Value '*' -Force
```

**Pourquoi** : la journalisation des blocs de script est la source la plus rentable
pour l'investigation (Event ID 4104). Coût : volume de logs — filtrez côté SIEM.

## 8. Audit avancé

```powershell
auditpol /set /subcategory:"Process Creation" /success:enable
auditpol /set /subcategory:"Logon" /success:enable /failure:enable
auditpol /set /subcategory:"Special Logon" /success:enable
auditpol /set /subcategory:"Audit Policy Change" /success:enable
```

Ajoutez la ligne de commande dans les événements 4688 :

```powershell
New-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System\Audit' `
  -Name ProcessCreationIncludeCmdLine_Enabled -PropertyType DWord -Value 1 -Force
```

## 9. Pare-feu : refus entrant par défaut + journalisation

```powershell
Set-NetFirewallProfile -Profile Domain,Public,Private -DefaultInboundAction Block
Set-NetFirewallProfile -Profile Domain,Public,Private -LogBlocked $true
Get-NetFirewallProfile | Select-Object Name, DefaultInboundAction, LogBlocked
```

## 10. Réduction du bruit de découverte réseau

```powershell
# LLMNR
New-ItemProperty 'HKLM:\SOFTWARE\Policies\Microsoft\Windows NT\DNSClient' `
  -Name EnableMulticast -PropertyType DWord -Value 0 -Force
# NetBIOS sur TCP/IP : désactiver par DHCP/GPO (option 001)
```

**Pourquoi** : LLMNR/NBT-NS sont les cibles du poisoning (Responder). Les couper casse
les résolutions d'anciens noms mal configurés — à annoncer avant.

## 11. Contrôle des administrateurs locaux

```powershell
Get-LocalGroupMember -Group Administrators
```

Objectif : **un** compte d'administration nominatif, pas de compte partagé, élévation
séparée du compte utilisateur.

## 12. Contrôle applicatif (WDAC ou AppLocker)

```powershell
Get-AppLockerPolicy -Effective | Select-Object -ExpandProperty RuleCollections
```

**Pourquoi** : dernier rempart contre l'exécution d'un binaire non approuvé, y compris
un binaire signé détourné.

## Contrôle global

```powershell
# Résumé rapide de la posture
Get-MpComputerStatus | Select-Object AMServiceEnabled, RealTimeProtectionEnabled
Get-MpPreference | Select-Object EnableControlledFolderAccess, PUAProtection
Get-BitLockerVolume | Select-Object MountPoint, ProtectionStatus
Get-SmbServerConfiguration | Select-Object RequireSecuritySignature, EnableSMB1Protocol
```

!!! tip "Priorité si vous ne faites que trois choses"

    1. Protection LSA + Credential Guard (bloque l'extraction d'identifiants).
    2. Règle ASR « vol d'identifiants » + journalisation PowerShell (détection).
    3. LAPS + réduction des admins locaux (bloque la réutilisation de mots de passe).
