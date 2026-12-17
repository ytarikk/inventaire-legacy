# 2

Le .env est versionné a la racine du dépot, c'est un risque de fuite de donnees, il faut le purger l'ajouter au gitignore et creer un .env.example sans valeurs

Il n'y a aucune documentation a la racine du projet, on ne sait pas quel est le but du projet, il faut créer tout cela (README, gitignore, CONTRIBUTING et LICENCE)

Les messages des commits ne permettent pas de tracer le projet, il faut ajouter une convention dans le CONTRIBUTING

notes.txt et .depot paraissent inutile au projet, il faudrait soit les documenter, soit les supprimer ou les ranger.

il ya la présence de branches non fusionnées et mortes, il faudrait vérifier test-marc et le supprimer et prévoir un conflit lors de la fusion de arrondi et nouvelle-tva qui modifient la meme ligne de Panier.java


# 3
Si le dépot avait été deja public il aurait fallu réévoquer touts les secrets du .env, et dire toute l'équipe de recloner le dépot afin qu'il ne reste plus de trace de l'ancien historique. 

