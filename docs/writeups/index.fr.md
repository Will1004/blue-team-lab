# Writeups

Des comptes rendus de labs et de CTF, écrits avec un angle **défensif** : ce que
l'exercice apprend sur la détection, la journalisation ou la réponse à incident.

## Règles de publication

- Uniquement des challenges **terminés** ou des labs personnels.
- **Aucun flag actif** : les valeurs sont tronquées ou remplacées par `flag{redacted}`.
- Aucune cible réelle, aucune donnée personnelle, aucun token de plateforme.
- Chaque writeup indique la difficulté, les outils et les **limites** de la méthode.

## Publiés

| Writeup | Type | Thème défensif |
| --- | --- | --- |
| [Shark1 — analyse PCAP](cylab-shark1.md) | Forensics réseau | Ce qu'un analyste peut reconstituer depuis une capture |

## Format d'un writeup

```text
1. Contexte      — plateforme, catégorie, difficulté, périmètre
2. Énoncé        — ce qui est fourni, sans le spoiler
3. Démarche      — hypothèses, outils, commandes
4. Résultat      — la preuve, avec les valeurs sensibles masquées
5. Côté défense  — journalisation, détection, enseignement réutilisable
```

La section 5 est la plus importante : un writeup qui ne dit que « j'ai trouvé le flag »
n'apprend rien à une équipe blue team.
