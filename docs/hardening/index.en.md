# Hardening

Hardening is not about applying 400 settings: it is about **removing the shortest
attack paths** and being able to prove it was done.

## Approach

1. **Prioritise by impact** — credential theft, code execution, lateral movement.
2. **Automate** — an un-automated setting eventually gets forgotten or drifts.
3. **Verify** — every baseline ships with its verification command.
4. **Measure drift** — a setting that rolls back is a signal, not a detail.

## Published baselines

| Baseline | Target | Key points |
| --- | --- | --- |
| [Windows — the 12 settings that matter](windows-baseline.md) | Windows 10/11, Server 2019+ | Credential Guard, ASR, LAPS, logging |

## What I avoid

- Applying a copy-pasted baseline without testing: a badly validated hardening breaks
  a business application and is rolled back within a week.
- Stacking settings without documentation: no trace, no audit.
- Confusing compliance with security: a perfectly configured CIS benchmark can still
  be owned.

!!! note "Automation"

    Matching Ansible playbooks live in
    [ansible-infra-automation](https://github.com/Will1004/ansible-infra-automation)
    and drift monitoring in [monitoring-stack](https://github.com/Will1004/monitoring-stack).
