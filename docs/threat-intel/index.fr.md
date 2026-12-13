# Veille & IOCs

La veille ne sert à rien si elle ne change pas une décision : patcher, détecter,
ou ignorer en connaissance de cause.

## Priorisation

1. **Exploitation active** — l'avis mentionne une exploitation dans la nature
   (CISA KEV, CERT-FR, éditeur).
2. **Exposition réelle** — le produit concerné est dans mon inventaire, et la fonction
   vulnérable est joignable.
3. **Impact** — exécution de code, authentification contournée, élévation de privilèges.
4. **Détectabilité** — puis-je voir l'exploitation dans mes logs ? Sinon, c'est un
   risque aveugle à traiter par le patch ou l'isolation.

## Sources suivies

| Source | Usage |
| --- | --- |
| [CERT-FR](https://www.cert.ssi.gouv.fr/) | Avis et alertes francophones, contexte local |
| [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) | Vulnérabilités exploitées dans la nature |
| [NVD](https://nvd.nist.gov/) | Scores CVSS, produits affectés |
| Avis éditeurs | Correctifs réels, contournements, versions |
| [MITRE ATT&CK](https://attack.mitre.org/) | Cartographie des techniques observées |

## Format de publication

- Une fiche par sujet, datée, avec la **source primaire** en lien.
- Séparer clairement : **fait** / **hypothèse** / **non vérifié**.
- Indiquer l'action attendue : *patcher*, *surveiller*, *ignorer*, avec l'échéance.
- Aucun IOC n'est publié sans contexte ni date d'expiration.

## Fiches

| Fiche | Contenu |
| --- | --- |
| [Format d'IOC](ioc-format.md) | Ce qui est utile à partager, et comment le structurer |

!!! warning "Ne publiez pas de données clients"

    Un IOC issu d'un incident réel peut contenir des noms internes, des IP privées ou
    des identifiants. Anonymisez avant diffusion, ou ne diffusez pas.
