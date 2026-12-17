# Changelog

Toutes les modifications notables du projet inventaire-legacy sont documentées ici.

## [1.0.0] - 2026-12-17

### Ajouté
- Documentation du dépôt : README.md, CONTRIBUTING.md, AUDIT.md, LICENSE et journal.md.
- Fichier .env.example et .gitignore.
- Classes Java Panier.java et Stock.java.

### Modifié
- Panier.totalTtc() : application de la TVA à 5,5 % combinée avec l'arrondi au centime.

### Supprimé
- Retrait complet du fichier .env de tout l'historique Git.
- Suppression des fichiers inutiles target/Panier.class, src/Panier.java.bak et notes.txt.