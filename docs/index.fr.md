# Blue Team Lab

**Détection, durcissement, réponse à incident — et ce que j'apprends en chemin.**

Ce site rassemble mes travaux défensifs : règles de détection commentées, baselines
de durcissement, retours de lab/CTF, cheatsheets de triage et veille technique.
Tout est publié, versionné et corrigeable sur
[GitHub](https://github.com/Will1004/blue-team-lab).

!!! warning "Périmètre"

    Les techniques décrites ici sont destinées à des environnements **autorisés** :
    labs personnels, CTF, programmes de bug bounty avec scope explicite, infrastructure
    dont j'ai la responsabilité. Aucune cible réelle n'est testée sans accord écrit.

## Ce que vous trouverez

| Section | Contenu |
| --- | --- |
| **[Détections](detections/index.md)** | Règles Sigma/YARA, mapping MITRE ATT&CK, tuning et faux positifs |
| **[Durcissement](hardening/index.md)** | Baselines Windows/Linux, GPO, playbooks Ansible, checklists CIS |
| **[Writeups](writeups/index.md)** | Labs, CTF et exercices, avec méthode et enseignements défensifs |
| **[Notes & cheatsheets](notes/index.md)** | Triage IR, requêtes KQL/Splunk/EDR, réflexes d'investigation |
| **[Veille & IOCs](threat-intel/index.md)** | Synthèses de vulnérabilités et format d'IOC partageable |

## Dernières publications

- **2026-12-14** — [Règle Sigma : accès à LSASS](detections/lsass-access.md) (T1003.001)
- **2026-12-14** — [Baseline Windows : les 12 réglages qui comptent](hardening/windows-baseline.md)
- **2026-12-14** — [Writeup : analyse PCAP « Shark1 »](writeups/cylab-shark1.md)
- **2026-12-14** — [Cheatsheet : les 15 premières minutes d'un triage](notes/ir-triage.md)
- **2026-12-14** — [Format d'IOC : ce qui est vraiment utile à partager](threat-intel/ioc-format.md)

## Comment je travaille

1. **Hypothèse** — un comportement suspect ou un risque documenté.
2. **Reproduction** — en lab, avec des données synthétiques ou un CTF.
3. **Détection** — une règle testée, avec ses limites écrites noir sur blanc.
4. **Publication** — nettoyage (aucun secret, aucun flag actif), puis mise en ligne.

## Langues

Chaque page existe en français et en anglais. Si une traduction manque, la version
française s'affiche par défaut — la mention est visible dans le bandeau du site.

## Contact

- GitHub : [@Will1004](https://github.com/Will1004)
- Signaler une erreur : ouvrir une *issue* sur le dépôt
- Vulnérabilité dans ce dépôt : voir [SECURITY.md](https://github.com/Will1004/blue-team-lab/blob/main/SECURITY.md)
