# Détections

Une règle de détection n'est pas un fichier YAML : c'est une **hypothèse sur un
comportement**, plus une source de logs fiable, plus une tolérance au bruit assumée.

## Principes

- **Un comportement, pas un outil.** Détecter l'accès à la mémoire de `lsass.exe`
  survit au changement d'outil ; détecter `mimikatz.exe` ne survit pas à un renommage.
- **Écrire les faux positifs.** Une règle sans section `falsepositives` documentée
  est une règle qui sera désactivée dans les trois mois.
- **Mesurer.** Taux de déclenchement par jour, par hôte, par règle. Si une alerte
  sort 200 fois par jour, elle ne sera pas lue.
- **Versionner.** Chaque règle a un `id` stable, une date, un auteur et un historique.

## Règles publiées

| Règle | Technique | Niveau | Source de logs |
| --- | --- | --- | --- |
| [Accès mémoire à LSASS](lsass-access.md) | [T1003.001](https://attack.mitre.org/techniques/T1003/001/) | <span class="badge badge-high">high</span> | Sysmon 10, Security 4656/4663 |

## Structure d'une règle

```text
rules/sigma/
└── win_lsass_access.yml     # règle Sigma, testée, avec faux positifs
```

Chaque page de détection contient : la logique, le mapping ATT&CK, les sources de
logs nécessaires, la validation, les faux positifs connus et les requêtes équivalentes
(KQL / SPL) pour les plateformes qui ne lisent pas Sigma.

## Validation

Avant publication, chaque règle est exécutée contre des données de lab :

1. **Positif** — génération du comportement en lab isolé (outil documenté, autorisé).
2. **Négatif** — exécution des processus légitimes proches (EDR, sauvegarde, admin).
3. **Ajustement** — réduction du périmètre jusqu'à zéro faux positif sur le jeu de test.

!!! tip "Convertir une règle Sigma"

    `sigma-cli` permet de générer les requêtes pour Splunk, Sentinel, Elastic ou
    QRadar : `sigma convert -t splunk rules/sigma/win_lsass_access.yml`.
    Toujours **relire** la sortie : la conversion perd parfois les filtres.
