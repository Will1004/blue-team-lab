# Contribuer

Merci de l'intérêt porté au projet. Ce dépôt est une base de connaissances
personnelle, mais les corrections factuelles et les suggestions sont bienvenues.

## Signaler une erreur

- Ouvrez une *issue* en précisant la page, la version, et la source de référence.
- Pour une faille de sécurité dans ce dépôt (workflow, dépendance), voir
  [SECURITY.md](SECURITY.md) et n'ouvrez **pas** d'issue publique.

## Proposer une modification

1. Forkez le dépôt et créez une branche `fix/<sujet>` ou `feat/<sujet>`.
2. Respectez la structure bilingue : `page.fr.md` + `page.en.md`.
3. Vérifiez localement :

   ```bash
   pip install -r requirements.txt
   mkdocs build --strict
   ```

4. Ouvrez une pull request en décrivant le changement et sa source.

## Règles de contenu

- Pas de secret, token, mot de passe, flag de challenge actif ni donnée personnelle.
- Pas de cible réelle sans autorisation explicite et documentée.
- Toute règle de détection doit préciser : logique, source de logs, faux positifs connus.
- Les captures d'écran doivent être anonymisées (utilisateurs, IP internes, domaines).

## Style

- Markdown, phrases courtes, listes plutôt que paragraphes denses.
- Blocs de code avec langage explicite.
- Titres en sentence case, pas de majuscules décoratives.
