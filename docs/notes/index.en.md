# Notes & cheatsheets

Short references you can use **during** an investigation, not after it.

## Writing rules

- One sheet = one task. If it spans more than two screens, it is badly split.
- Every command is **tested** and its expected output is described.
- Example values are fictional (`192.0.2.0/24`, `example.com`, `CORP\user`).

## Published

| Sheet | Purpose |
| --- | --- |
| [IR triage — the first 15 minutes](ir-triage.md) | Frame, preserve, decide |
| [IOC format](../threat-intel/ioc-format.md) | Share without polluting |

## Conventions

| Element | Convention |
| --- | --- |
| Hosts | `HOST-XX` |
| Users | `CORP\user` |
| Internal IPs | `10.0.0.0/8`, `192.168.0.0/16` |
| External IPs | `192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24` (RFC 5737) |
| Domains | `example.com`, `example.net` |
| Hashes | `e3b0c442…` (sha256 of an empty string, never real malware) |

!!! tip "The reflex that saves you"

    Before any action: **write down the time, the alert source, and what you are
    about to touch**. An investigation without a timeline becomes an opinion.
