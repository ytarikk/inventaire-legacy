# Retour d'expérience — Tarik

# 1 - Ce que j'ai fait (avec preuves)
- J1 :
    - Exécution de `starter/creer-depot.sh` et création de `journal.md` avec le hash du commit initial.
    - Rédaction de `AUDIT.md` listant les défauts.
    - Purge du secret `.env` de tout l'historique avec `git filter-repo --invert-paths --path .env --force` (vérifié avec `git log --all -- .env` vide).
- J2 :
    - Publication du dépôt public sur GitHub avec toutes les branches.
    - Ajout de Yasyn en collaborateur et activation du ruleset de protection de `main`.
    - Création du milestone `v1.0.0`, des issues `#1` à `#5` et du board GitHub Projects (À faire / En cours / Fait).
- J3 / J4 :
    - Revues détaillées (commentaires sur des lignes précises du diff), approbations et merges des PR de Yasyn : `#6`, `#7`, `#8` (et les suivantes `#1`, `#3`, `#5`).
    - Remplissage des fichiers de base du J1 (`README.md`, `CONTRIBUTING.md`, `.gitignore`, `LICENSE`, `.env.example`).

# 2 - Ce qui a coincé
- Environnement WSL : `gh`, `git-filter-repo` et `javac` (JDK 17) n'étaient pas installés dans Ubuntu au départ ; il a fallu les installer via `apt` et s'authentifier avec `gh auth login`.
- Fichiers J1 vides sur GitHub : certains fichiers (`README.md`, `CONTRIBUTING.md`, `.gitignore`, `LICENSE`, `.env.example`) ont été poussés vides et `LICENSE` avait été nommé `LICENCE`.
- Protection de `main` : le ruleset n'avait pas été laissé actif / correctement sauvegardé au premier essai.

# 3 - Ce que je referais autrement
- Vérifier le contenu non vide de chaque fichier avec `ls -la` et `git diff --cached` avant le tout premier commit/push du J1.
- Vérifier immédiatement que le ruleset de protection de `main` apparaît bien en "Active" avant de laisser mon binôme ouvrir ses PR.
- Anticiper la vérification des outils (`gh`, `javac`, `git-filter-repo`) avant de démarrer le TP.