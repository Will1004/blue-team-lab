# Notes & cheatsheets

Des fiches courtes, utilisables **pendant** une investigation, pas après.

## Règles d'écriture

- Une fiche = une tâche. Si elle dépasse deux écrans, elle est mal découpée.
- Chaque commande est **testée** et sa sortie attendue est décrite.
- Les valeurs d'exemple sont fictives (`192.0.2.0/24`, `example.com`, `CORP\user`).

## Publiées

| Fiche | Usage |
| --- | --- |
| [Triage IR — les 15 premières minutes](ir-triage.md) | Cadrer, préserver, décider |
| [Format d'IOC](../threat-intel/ioc-format.md) | Partager sans polluer |

## Conventions

| Élément | Convention |
| --- | --- |
| Hôtes | `HOST-XX` |
| Utilisateurs | `CORP\user` |
| IP internes | `10.0.0.0/8`, `192.168.0.0/16` |
| IP externes | `192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24` (RFC 5737) |
| Domaines | `example.com`, `example.net` |
| Hashes | `e3b0c442…` (sha256 d'une chaîne vide, jamais un vrai malware) |

!!! tip "Le réflexe qui sauve"

    Avant toute action : **noter l'heure, la source de l'alerte, et ce que vous
    allez toucher**. Une investigation sans chronologie devient une opinion.
