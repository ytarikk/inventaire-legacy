# Guide de contribution

La branche `main` est protégée : aucun commit direct n'est autorisé.

## 1. Nommage des branches
Créez toujours une branche depuis `main` à jour avec un préfixe explicite :
- `feat/<description>` : nouvelle fonctionnalité
- `fix/<description>` : correction de bug ou de conflit
- `docs/<description>` : documentation (`README.md`, `CHANGELOG.md`, `rex-*.md`, etc.)
- `chore/<description>` : tâches techniques ou nettoyage (`.gitignore`, suppression de fichiers compilés)

## 2. Format des messages de commit
Utilisez des messages courts et explicites au format Conventional Commits :
- `feat: ...`
- `fix: ...`
- `docs: ...`
- `chore: ...`

Exemples : `chore: suppression de target/ et Panier.java.bak` ou `docs: rédaction du CHANGELOG.md`.

## 3. Règles de Pull Request (PR)
- Chaque PR doit être liée à une issue existante avec le mot-clé `Closes #<numéro>` dans la description.
- La compilation (`javac src/*.java`) doit passer sans erreur.
- **1 approbation obligatoire** d'un autre membre du binôme avant fusion.
- La revue doit commenter un endroit précis du diff (pas juste « OK »).