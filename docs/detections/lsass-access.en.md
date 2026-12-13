# Detection — LSASS memory access

<span class="badge badge-high">high</span> · Technique: [T1003.001 — LSASS Memory](https://attack.mitre.org/techniques/T1003/001/)

## The behaviour

`lsass.exe` holds the authentication secrets of the Windows session (hashes, Kerberos
tickets, sometimes plaintext passwords depending on configuration). A process opening
its memory with **read** and **query** rights is either a legitimate admin tool or an
attempt to extract credentials.

So we do not detect a tool: we detect **an abnormal memory access to LSASS**.

## Required log sources

| Source | Event | What we get |
| --- | --- | --- |
| Sysmon | Event ID 10 (`ProcessAccess`) | Source process, target, `GrantedAccess`, calling process |
| Windows Security | 4656 / 4663 | Kernel object access (if object auditing is enabled) |
| EDR | `process_access` telemetry | Sysmon equivalent, with binary reputation |

Without Sysmon 10 or an equivalent EDR, the detection is **blind**: Windows object
auditing is too noisy and too expensive to enable fleet-wide.

## Rule logic

1. **Target** — `TargetImage` ends with `\lsass.exe`.
2. **Rights** — `GrantedAccess` among typical memory-read combinations
   (`0x1010`, `0x1410`, `0x143a`, `0x1fffff`).
3. **Exclusions** — processes known to read memory without malicious intent.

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

Full, downloadable rule: [`rules/sigma/win_lsass_access.yml`](https://github.com/Will1004/blue-team-lab/blob/main/rules/sigma/win_lsass_access.yml).

## Platform equivalents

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

## Known false positives

- **Security agents** scanning memory (EDR scan, antivirus).
- **Backup / monitoring tools** reading process state.
- **Debug sessions** by an administrator (Visual Studio, WinDbg).
- **`taskmgr.exe`** when a user opens the details tab with elevation.

Recommended handling:

1. Exclude only by **full, signed path** — never by file name alone.
2. Alert when an **unsigned** process, or one running from `%TEMP%`, `%APPDATA%`,
   a network share, or a freshly created binary accesses LSASS.
3. Keep a `medium` alert for excluded cases: they change versions, and therefore behaviour.

## Lab validation

1. Isolated Windows machine, Sysmon installed with the SwiftOnSecurity configuration.
2. Generate a controlled memory access (documented tool, offline).
3. Confirm the alert, then replay negative cases (taskmgr, EDR agent).
4. Record the false positive rate over 24h before enabling in production.

!!! danger "Acknowledged limitation"

    An attacker using a signed binary already present on the host and already excluded
    will bypass this rule. That is why it complements **Credential Guard** and the ASR
    rule "block credential stealing" — see [the Windows baseline](../hardening/windows-baseline.md).
