# Format d'IOC — ce qui est vraiment utile à partager

Un IOC sans contexte est un faux positif en puissance. Cette fiche décrit le minimum
à fournir pour qu'un autre analyste puisse agir sans rejouer toute l'investigation.

## Ce qui a de la valeur

| Type | Valeur | Commentaire |
| --- | --- | --- |
| Hash SHA-256 de binaire | Élevée | Précis, durable, mais cassé par une recompilation |
| Domaine / URL | Moyenne | Périssable, souvent partagé entre clients (CDN) |
| IP | Faible à moyenne | Volatile, mutualisée, souvent un CDN ou un relais |
| Comportement (TTP) | **Très élevée** | Survit au changement d'infrastructure |
| Requête de détection | **Très élevée** | Directement déployable |

Règle simple : **privilégiez le comportement**, utilisez l'infrastructure comme
complément, jamais comme fondation.

## Informations obligatoires

1. **Contexte** — quel incident, quel secteur, quelle période.
2. **Date de première et dernière observation**.
3. **Confiance** — certain / probable / à confirmer.
4. **Portée** — clients concernés, faux positifs connus.
5. **Action recommandée** — bloquer, surveiller, chasser.
6. **Expiration** — un IOC sans date de péremption vieillit mal.
7. **Marquage TLP** — TLP:CLEAR, TLP:GREEN, TLP:AMBER, TLP:RED.

## Modèle YAML

```yaml
# Exemple fictif — aucune de ces valeurs n'est réelle.
tlp: TLP:CLEAR
title: "Exemple — charge utile déposée dans %TEMP%"
first_seen: 2026-12-01
last_seen: 2026-12-10
confidence: probable
context: >
  Chaîne d'exécution observée en lab : document bureautique -> processus enfant ->
  binaire non signé dans %TEMP% contactant un domaine récemment enregistré.
indicators:
  - type: sha256
    value: e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855
    note: "sha256 d'une chaîne vide, valeur d'exemple"
  - type: domain
    value: cdn-update.example.com
    note: "domaine fictif, réservé à la documentation"
  - type: ipv4
    value: 203.0.113.10
    note: "RFC 5737, non routable"
detection:
  - description: "Processus non signé exécuté depuis %TEMP% avec connexion sortante"
    sigma: https://github.com/Will1004/blue-team-lab/blob/main/rules/sigma/win_lsass_access.yml
false_positives:
  - "Installeurs auto-extractibles exécutés depuis %TEMP%"
recommended_action: hunt
expires: 2027-03-10
```

## Avant de publier

- [ ] Aucune donnée client, aucun nom interne, aucune IP privée.
- [ ] Hashes recalculés et vérifiés (pas de copier-coller depuis un mail).
- [ ] Domaine vérifié comme non légitime (pas un CDN partagé).
- [ ] Date d'expiration fixée.
- [ ] Faux positifs documentés.
- [ ] Marquage TLP choisi explicitement.

## Formats d'échange

| Format | Usage |
| --- | --- |
| YAML lisible | Partage humain, revue rapide |
| [STIX 2.1](https://oasis-open.github.io/cti-documentation/) | Échange automatisé entre plateformes |
| [MISP](https://www.misp-project.org/) | Partage communautaire, corrélation |
| CSV | Tableur, intégration simple dans un SIEM |

!!! danger "L'erreur classique"

    Publier une liste d'IP « malveillantes » sans contexte : trois semaines plus tard,
    ces IP hébergent un service légitime, et la règle de blocage casse la production.
    Toujours dater, toujours contextualiser, toujours prévoir l'expiration.
