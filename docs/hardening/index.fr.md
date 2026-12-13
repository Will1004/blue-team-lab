# Durcissement

Durcir, ce n'est pas appliquer 400 réglages : c'est **retirer les chemins d'attaque
les plus courts** et pouvoir prouver que c'est fait.

## Approche

1. **Prioriser par impact** — vol d'identifiants, exécution de code, mouvement latéral.
2. **Automatiser** — un réglage non automatisé finit par être oublié ou divergent.
3. **Vérifier** — chaque baseline est livrée avec sa commande de contrôle.
4. **Mesurer la dérive** — un réglage qui revient en arrière est un signal, pas un détail.

## Baselines publiées

| Baseline | Cible | Points clés |
| --- | --- | --- |
| [Windows — les 12 réglages qui comptent](windows-baseline.md) | Postes et serveurs Windows 10/11, Server 2019+ | Credential Guard, ASR, LAPS, journalisation |

## Ce que je ne fais pas

- Appliquer une baseline « copiée-collée » sans test : un durcissement mal validé
  casse une application métier et se retrouve désactivé en une semaine.
- Empiler les réglages sans documentation : sans trace, pas d'audit possible.
- Confondre conformité et sécurité : un CIS Benchmark à 100 % mal configuré reste
  une cible.

!!! note "Automatisation"

    Les playbooks Ansible correspondants vivent dans
    [ansible-infra-automation](https://github.com/Will1004/ansible-infra-automation)
    et la supervision des écarts dans
    [monitoring-stack](https://github.com/Will1004/monitoring-stack).
