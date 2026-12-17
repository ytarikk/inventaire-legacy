# Retour d'expérience - Yasyn

## Ce que j'ai fait

- J'ai complété les issues #1 à #5 (labels, assignations et critères de fin) et supprimé les fichiers inutiles target/Panier.class, src/Panier.java.bak et notes.txt (commit 4f07db6, PR #8 qui ferme l'issue #2).
- Pour le J3, j'ai d'abord écrit ma prédiction datée dans journal.md (commit 77820ef, PR #6), puis ouvert la PR #7 pour arrondi. Ensuite j'ai résolu le conflit sur Panier.java ligne 9 avec nouvelle-tva en combinant la TVA 5,5 % et l'arrondi au centime (commit 2be58c4, PR #9 qui ferme l'issue #1).
- Pour le J4, j'ai rédigé CHANGELOG.md (commit 02328b5, PR #11 qui ferme l'issue #3), créé le tag annoté v1.0.0 et publié la release v1.0.0 sur GitHub.
- J'ai relu, commenté sur des lignes précises et mergé les PR de Tarik : PR #10 (commentaires sur .gitignore et README.md, merge 5c965c6) et PR #12 (commentaire ligne 13 sur rex-tarik.md, merge 928fad0).

## Ce qui a coincé

- Au début, gh, javac et git-filter-repo n'étaient pas reconnus dans le terminal IntelliJ à cause du PATH.
- Mes premiers commits n'étaient pas liés à mon compte GitHub yasynA car mon mail Git local était différent, j'ai dû l'ajouter en email secondaire sur GitHub.
- En résolvant le conflit sur Panier.java, j'ai fait deux petites erreurs avant de tester (deux return à la suite, puis / 100 au lieu de / 100.0).
- Sur la PR #10 j'ai envoyé ma revue en Comment au lieu d'Approve au premier coup, donc le merge était bloqué.

## Ce que je referais autrement

- Vérifier mon mail Git et tous les outils avant de faire le premier commit.
- Mieux vérifier ensemble les fichiers de base (README, .gitignore, protection de main) dès le début avant d'ouvrir les PR.
- Toujours compiler et lancer le programme juste après une résolution de conflit.