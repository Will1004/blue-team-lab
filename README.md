# Blue Team Lab

[![Docs](https://github.com/Will1004/blue-team-lab/actions/workflows/pages.yml/badge.svg)](https://github.com/Will1004/blue-team-lab/actions/workflows/pages.yml)
[![Site](https://img.shields.io/badge/site-will1004.github.io%2Fblue--team--lab-3f51b5)](https://will1004.github.io/blue-team-lab/)
[![Licence contenu](https://img.shields.io/badge/contenu-CC%20BY--SA%204.0-lightgrey)](https://creativecommons.org/licenses/by-sa/4.0/)
[![Licence code](https://img.shields.io/badge/code-MIT-blue)](LICENSE)

Base de connaissances **blue team** publiée en continu : détections, durcissement,
writeups de lab/CTF, cheatsheets de réponse à incident et veille.

👉 **Site : <https://will1004.github.io/blue-team-lab/>**

## Contenu

| Section | Ce que vous y trouverez |
| --- | --- |
| **Détections** | Règles Sigma/YARA commentées, mapping MITRE ATT&CK, tuning et faux positifs |
| **Durcissement** | Baselines Windows/Linux, GPO, playbooks Ansible, checklists CIS |
| **Writeups** | Labs, CTF et exercices, avec méthode et enseignements défensifs |
| **Notes & cheatsheets** | Triage IR, requêtes KQL/Splunk/EDR, réflexes d'investigation |
| **Veille & IOCs** | Synthèses de vulnérabilités et format d'IOC partageable |

## Principes

- **Périmètre strict** : uniquement des cibles autorisées (CTF, labs, mon infrastructure).
- **Aucune donnée sensible** : ni secrets, ni flags de challenges actifs, ni données personnelles.
- **Reproductibilité** : chaque règle et chaque procédure est testée avant publication.
- **Honnêteté technique** : les limites et faux positifs connus sont documentés.

## Stack

- [MkDocs Material](https://squidfunk.github.io/mkdocs-material/) + [mkdocs-static-i18n](https://ultrabug.github.io/mkdocs-static-i18n/) (bilingue FR/EN)
- Déploiement automatique sur GitHub Pages via GitHub Actions
- Build vérifié en `--strict`

## Développement local

```bash
python -m venv .venv
# Windows : .venv\Scripts\activate
source .venv/bin/activate
pip install -r requirements.txt
mkdocs serve      # http://127.0.0.1:8000
mkdocs build --strict
```

## Ajouter une page

1. Créer `docs/<section>/<slug>.fr.md` **et** `docs/<section>/<slug>.en.md`.
2. Ajouter l'entrée dans `nav` de `mkdocs.yml` (sans suffixe de langue).
3. Vérifier `mkdocs build --strict` puis pousser sur `main`.

## Licence

- **Contenu** (textes, règles, schémas) : [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **Code** (scripts, workflows) : [MIT](LICENSE)

## Avertissement

Ce dépôt est pédagogique et défensif. Les techniques décrites ne doivent être
utilisées que sur des systèmes dont vous avez l'autorisation écrite.
