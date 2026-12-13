# Detections

A detection rule is not a YAML file: it is a **hypothesis about behaviour**, plus a
reliable log source, plus an accepted noise level.

## Principles

- **Detect behaviour, not tools.** Detecting access to `lsass.exe` memory survives a
  tool change; detecting `mimikatz.exe` does not survive a rename.
- **Write down false positives.** A rule without a documented `falsepositives` section
  will be disabled within three months.
- **Measure.** Alerts per day, per host, per rule. If a rule fires 200 times a day,
  nobody reads it.
- **Version.** Every rule has a stable `id`, a date, an author and a history.

## Published rules

| Rule | Technique | Level | Log source |
| --- | --- | --- | --- |
| [LSASS memory access](lsass-access.md) | [T1003.001](https://attack.mitre.org/techniques/T1003/001/) | <span class="badge badge-high">high</span> | Sysmon 10, Security 4656/4663 |

## Rule layout

```text
rules/sigma/
└── win_lsass_access.yml     # tested Sigma rule, with false positives
```

Each detection page contains: the logic, ATT&CK mapping, required log sources,
validation, known false positives and equivalent queries (KQL / SPL) for platforms
that do not consume Sigma.

## Validation

Before publication, every rule runs against lab data:

1. **Positive** — generate the behaviour in an isolated lab (documented, authorized tool).
2. **Negative** — run close legitimate processes (EDR, backup, admin tooling).
3. **Tuning** — narrow the scope until zero false positives on the test set.

!!! tip "Converting a Sigma rule"

    `sigma-cli` generates queries for Splunk, Sentinel, Elastic or QRadar:
    `sigma convert -t splunk rules/sigma/win_lsass_access.yml`.
    Always **review** the output: conversion sometimes drops filters.
