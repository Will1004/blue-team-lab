# Cheatsheet — the first 15 minutes of a triage

Goal: turn an alert into a **decision** (false positive, confirmed incident, escalation)
without destroying evidence.

## Minute 0–3: frame it

- [ ] Record: alert time, source (SIEM/EDR/mail), rule that fired, severity.
- [ ] Identify the asset: owner, criticality, hosted data.
- [ ] Check whether the alert is **already known** (existing ticket, documented exception).
- [ ] Announce in the incident channel: "I'm on it, back in 15 minutes".

## Minute 3–8: observe without touching

```powershell
# Windows — process context (read-only)
Get-CimInstance Win32_Process |
  Where-Object { $_.Name -match 'powershell|cmd|wscript|mshta|rundll32' } |
  Select-Object ProcessId, ParentProcessId, Name, CommandLine, CreationDate

# Active network connections
Get-NetTCPConnection -State Established |
  Select-Object LocalPort, RemoteAddress, RemotePort, OwningProcess

# Quick persistence check
Get-CimInstance Win32_StartupCommand | Select-Object Name, Command, Location
```

```bash
# Linux — processes and connections
ps -eo pid,ppid,user,etime,cmd --sort=-etime | head -30
ss -tupn state established
crontab -l; systemctl list-timers --all
```

**Do not**: delete a file, reboot the host, clear a log, or run a full antivirus scan
before exporting volatile artefacts.

## Minute 8–12: correlate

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

Questions to ask the data:

1. Is this process **normal** on this host? (30-day baseline)
2. Is the parent coherent? (Office → `powershell` is abnormal)
3. Is there **lateral movement**? (same artefacts on other hosts)
4. Is there **exfiltration**? (unusual outbound volume, long DNS labels)

## Minute 12–15: decide

| Finding | Decision |
| --- | --- |
| Expected, documented, signed artefact | False positive → document, tune the rule |
| Unknown, unsigned artefact with persistence | Incident → network isolation, escalate |
| Uncertain | Treat as an incident, keep the evidence, escalate |

## Preserve evidence

```powershell
# Export volatile artefacts before any remediation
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

Hash suspicious binaries, not entire memory images:

```powershell
Get-FileHash "C:\path\suspect.exe" -Algorithm SHA256
```

## What makes a triage fail

- Rebooting the machine "to see" → volatile artefacts lost.
- Looking only for the malware name → the attacker renamed it.
- Concluding on a single host → lateral movement is the rule, not the exception.
- Forgetting to record timestamps → unusable timeline in the post-mortem.
