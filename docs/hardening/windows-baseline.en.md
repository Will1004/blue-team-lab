# Windows baseline — the 12 settings that matter

Goal: reduce credential theft, code execution and lateral movement across Windows
10/11 and Server 2019+ fleets. Each item lists **what**, **why**, and **how to verify**.

!!! warning "Test before production"

    These settings have a cost: application compatibility, CPU load, larger logs.
    Deploy in rings (pilot → 10% → 100%) and keep a rollback path.

## 1. Credential Guard and LSA protection

```powershell
# LSA protection (LSASS as a protected process, reboot required)
New-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Control\Lsa' `
  -Name RunAsPPL -PropertyType DWord -Value 1 -Force

# Verification
Get-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Control\Lsa' RunAsPPL
```

**Why**: even with admin rights, extracting LSASS secrets becomes very hard. Breaks
some poorly written authentication drivers.

## 2. ASR rules (Attack Surface Reduction)

```powershell
$asr = @(
  '9e6c4e1f-7d60-472f-ba1a-a39ef669e4b2', # Block credential stealing
  'd3e037e1-3eb8-44c8-a917-57927947596d', # Block obfuscated script execution
  'be9ba2d9-53ea-4cdc-84e5-9b1eeee46550', # Block Office child processes
  '5beb7efe-fd9a-4556-801d-275e5ffc04cc'  # Block executable content from email
)
$asr | ForEach-Object {
  Add-MpPreference -AttackSurfaceReductionRules_Ids $_ `
    -AttackSurfaceReductionRules_Actions Enabled
}
Get-MpPreference | Select-Object -ExpandProperty AttackSurfaceReductionRules_Ids
```

**Why**: blocks whole attack chains (macro → child process → shell) without signatures.

## 3. Antivirus: cloud protection, PUA, tamper protection

```powershell
Set-MpPreference -MAPSReporting Advanced
Set-MpPreference -SubmitSamplesConsent SendSafeSamples
Set-MpPreference -PUAProtection Enabled
```

**Tamper protection** is enabled from the management portal, not from the command line —
by design.

## 4. Disk encryption

BitLocker with TPM + PIN or startup password on laptops. Verification:

```powershell
Get-BitLockerVolume | Select-Object MountPoint, VolumeStatus, ProtectionStatus
```

## 5. LAPS (local administrator passwords)

```powershell
# Built-in Windows LAPS (Windows 11 / Server 2022+)
Get-CimInstance -ClassName Win32_OperatingSystem | Select-Object Version
Get-LapsAADPassword | Select-Object DeviceName, AccountName
```

**Why**: removes the identical local password across the fleet, and therefore lateral
movement with `admin/password`.

## 6. SMB: mandatory signing, SMBv1 disabled

```powershell
Set-SmbServerConfiguration -RequireSecuritySignature $true -EnableSMB1Protocol $false -Force
Get-SmbServerConfiguration | Select-Object RequireSecuritySignature, EnableSMB1Protocol
```

**Why**: blocks NTLM relay and unsigned SMBv1 exchanges.

## 7. PowerShell logging

```powershell
$k = 'HKLM:\SOFTWARE\Policies\Microsoft\Windows\PowerShell\ScriptBlockLogging'
New-Item $k -Force | Out-Null
New-ItemProperty $k -Name EnableScriptBlockLogging -PropertyType DWord -Value 1 -Force

$m = 'HKLM:\SOFTWARE\Policies\Microsoft\Windows\PowerShell\ModuleLogging'
New-Item $m -Force | Out-Null
New-ItemProperty $m -Name EnableModuleLogging -PropertyType DWord -Value 1 -Force
New-ItemProperty $m -Name ModuleNames -PropertyType String[] -Value '*' -Force
```

**Why**: script block logging is the highest-value source for investigations
(Event ID 4104). Cost: log volume — filter on the SIEM side.

## 8. Advanced auditing

```powershell
auditpol /set /subcategory:"Process Creation" /success:enable
auditpol /set /subcategory:"Logon" /success:enable /failure:enable
auditpol /set /subcategory:"Special Logon" /success:enable
auditpol /set /subcategory:"Audit Policy Change" /success:enable
```

Add the command line to 4688 events:

```powershell
New-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System\Audit' `
  -Name ProcessCreationIncludeCmdLine_Enabled -PropertyType DWord -Value 1 -Force
```

## 9. Firewall: default inbound block + logging

```powershell
Set-NetFirewallProfile -Profile Domain,Public,Private -DefaultInboundAction Block
Set-NetFirewallProfile -Profile Domain,Public,Private -LogBlocked $true
Get-NetFirewallProfile | Select-Object Name, DefaultInboundAction, LogBlocked
```

## 10. Reduce network discovery noise

```powershell
# LLMNR
New-ItemProperty 'HKLM:\SOFTWARE\Policies\Microsoft\Windows NT\DNSClient' `
  -Name EnableMulticast -PropertyType DWord -Value 0 -Force
# NetBIOS over TCP/IP: disable via DHCP/GPO (option 001)
```

**Why**: LLMNR/NBT-NS are the targets of poisoning (Responder). Disabling them breaks
resolution of legacy, misconfigured names — announce it beforehand.

## 11. Control local administrators

```powershell
Get-LocalGroupMember -Group Administrators
```

Goal: **one** named administrative account, no shared account, elevation separated
from the day-to-day user account.

## 12. Application control (WDAC or AppLocker)

```powershell
Get-AppLockerPolicy -Effective | Select-Object -ExpandProperty RuleCollections
```

**Why**: last line of defence against executing an unapproved binary, including a
hijacked signed binary.

## Overall check

```powershell
Get-MpComputerStatus | Select-Object AMServiceEnabled, RealTimeProtectionEnabled
Get-MpPreference | Select-Object EnableControlledFolderAccess, PUAProtection
Get-BitLockerVolume | Select-Object MountPoint, ProtectionStatus
Get-SmbServerConfiguration | Select-Object RequireSecuritySignature, EnableSMB1Protocol
```

!!! tip "If you only do three things"

    1. LSA protection + Credential Guard (blocks credential extraction).
    2. ASR "credential stealing" rule + PowerShell logging (detection).
    3. LAPS + fewer local admins (blocks password reuse).
