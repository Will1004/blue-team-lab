# IOC format — what is actually worth sharing

An IOC without context is a false positive waiting to happen. This sheet describes the
minimum an analyst must provide so someone else can act without replaying the whole
investigation.

## What has value

| Type | Value | Comment |
| --- | --- | --- |
| Binary SHA-256 | High | Precise, durable, but broken by a recompile |
| Domain / URL | Medium | Perishable, often shared across customers (CDN) |
| IP | Low to medium | Volatile, shared hosting, often a CDN or relay |
| Behaviour (TTP) | **Very high** | Survives infrastructure changes |
| Detection query | **Very high** | Directly deployable |

Simple rule: **prefer behaviour**, use infrastructure as a complement, never as a
foundation.

## Mandatory information

1. **Context** — which incident, which sector, which period.
2. **First and last observation dates**.
3. **Confidence** — certain / probable / to confirm.
4. **Scope** — affected customers, known false positives.
5. **Recommended action** — block, monitor, hunt.
6. **Expiry** — an IOC without an expiry date ages badly.
7. **TLP marking** — TLP:CLEAR, TLP:GREEN, TLP:AMBER, TLP:RED.

## YAML template

```yaml
# Fictional example — none of these values is real.
tlp: TLP:CLEAR
title: "Example — payload dropped in %TEMP%"
first_seen: 2026-12-01
last_seen: 2026-12-10
confidence: probable
context: >
  Execution chain observed in a lab: office document -> child process -> unsigned
  binary in %TEMP% contacting a newly registered domain.
indicators:
  - type: sha256
    value: e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855
    note: "sha256 of an empty string, example value"
  - type: domain
    value: cdn-update.example.com
    note: "fictional, reserved for documentation"
  - type: ipv4
    value: 203.0.113.10
    note: "RFC 5737, non-routable"
detection:
  - description: "Unsigned process executed from %TEMP% with outbound connection"
    sigma: https://github.com/Will1004/blue-team-lab/blob/main/rules/sigma/win_lsass_access.yml
false_positives:
  - "Self-extracting installers executed from %TEMP%"
recommended_action: hunt
expires: 2027-03-10
```

## Before publishing

- [ ] No customer data, no internal names, no private IPs.
- [ ] Hashes recomputed and verified (not copy-pasted from an email).
- [ ] Domain verified as non-legitimate (not a shared CDN).
- [ ] Expiry date set.
- [ ] False positives documented.
- [ ] TLP marking explicitly chosen.

## Exchange formats

| Format | Use |
| --- | --- |
| Readable YAML | Human sharing, quick review |
| [STIX 2.1](https://oasis-open.github.io/cti-documentation/) | Automated exchange between platforms |
| [MISP](https://www.misp-project.org/) | Community sharing, correlation |
| CSV | Spreadsheet, simple SIEM ingestion |

!!! danger "The classic mistake"

    Publishing a list of "malicious" IPs without context: three weeks later those IPs
    host a legitimate service, and the block rule breaks production. Always date,
    always contextualise, always plan the expiry.
