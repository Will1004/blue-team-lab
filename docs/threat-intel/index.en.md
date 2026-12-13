# Threat intel & IOCs

Threat intel is useless if it does not change a decision: patch, detect, or knowingly
ignore.

## Prioritisation

1. **Active exploitation** — the advisory mentions exploitation in the wild
   (CISA KEV, CERT-FR, vendor).
2. **Real exposure** — the affected product is in my inventory, and the vulnerable
   function is reachable.
3. **Impact** — code execution, authentication bypass, privilege escalation.
4. **Detectability** — can I see the exploitation in my logs? If not, it is a blind
   risk to handle by patching or isolation.

## Sources followed

| Source | Use |
| --- | --- |
| [CERT-FR](https://www.cert.ssi.gouv.fr/) | French advisories and alerts, local context |
| [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) | Vulnerabilities exploited in the wild |
| [NVD](https://nvd.nist.gov/) | CVSS scores, affected products |
| Vendor advisories | Real fixes, workarounds, versions |
| [MITRE ATT&CK](https://attack.mitre.org/) | Mapping of observed techniques |

## Publication format

- One entry per topic, dated, with the **primary source** linked.
- Separate clearly: **fact** / **hypothesis** / **unverified**.
- State the expected action: *patch*, *monitor*, *ignore*, with a deadline.
- No IOC is published without context and an expiry date.

## Sheets

| Sheet | Content |
| --- | --- |
| [IOC format](ioc-format.md) | What is worth sharing, and how to structure it |

!!! warning "Never publish customer data"

    An IOC taken from a real incident may contain internal names, private IPs or
    credentials. Anonymise before sharing — or do not share.
