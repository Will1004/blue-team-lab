# Blue Team Lab

**Detection, hardening, incident response — and what I learn along the way.**

This site collects my defensive work: annotated detection rules, hardening baselines,
lab/CTF writeups, triage cheatsheets and technical watch notes. Everything is published,
versioned and open to corrections on [GitHub](https://github.com/Will1004/blue-team-lab).

!!! warning "Scope"

    Everything described here is meant for **authorized** environments: personal labs,
    CTFs, bug bounty programs with an explicit scope, and infrastructure I own. No real
    target is tested without written permission.

## What you will find

| Section | Content |
| --- | --- |
| **[Detections](detections/index.md)** | Sigma/YARA rules, MITRE ATT&CK mapping, tuning and false positives |
| **[Hardening](hardening/index.md)** | Windows/Linux baselines, GPO, Ansible playbooks, CIS checklists |
| **[Writeups](writeups/index.md)** | Labs, CTFs and exercises, with method and defensive lessons |
| **[Notes & cheatsheets](notes/index.md)** | IR triage, KQL/Splunk/EDR queries, investigation reflexes |
| **[Threat intel & IOCs](threat-intel/index.md)** | Vulnerability summaries and a shareable IOC format |

## Latest posts

- **2026-12-14** — [Sigma rule: LSASS access](detections/lsass-access.md) (T1003.001)
- **2026-12-14** — [Windows baseline: the 12 settings that matter](hardening/windows-baseline.md)
- **2026-12-14** — [Writeup: "Shark1" PCAP analysis](writeups/cylab-shark1.md)
- **2026-12-14** — [Cheatsheet: the first 15 minutes of a triage](notes/ir-triage.md)
- **2026-12-14** — [IOC format: what is actually worth sharing](threat-intel/ioc-format.md)

## How I work

1. **Hypothesis** — a suspicious behaviour or a documented risk.
2. **Reproduction** — in a lab, with synthetic data or a CTF.
3. **Detection** — a tested rule, with its limits written down.
4. **Publication** — sanitize (no secrets, no live flags), then publish.

## Languages

Every page exists in French and English. When a translation is missing, the French
version is served by default and the site banner makes it explicit.

## Contact

- GitHub: [@Will1004](https://github.com/Will1004)
- Report an error: open an *issue* on the repository
- Vulnerability in this repository: see [SECURITY.md](https://github.com/Will1004/blue-team-lab/blob/main/SECURITY.md)
