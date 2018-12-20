Welcome to the Intelligence---artificielle wiki!

Voici une petite page contenant l'essentiel des choses à savoir sur le projet .
N'hésiter pas à y ajouter des pages ou des informations supplémentaires afin d'améliorer la compréhension des autres membres.

Si vous repérez une erreur ou un changement important à apporter au code il serait agréable que vous créiez une issues dans le projet 



Descriptif rapide de comment fonctionne le projet :

   Quand le programme se lance le joueur entre dans un mode de sélection où il peut cliquer à l'écran pour interagir avec les objets ( faire apparaître des miroirs, changer leur orientation, les enlever, etc.) puis il clique sur démarrer pour lancer le jeu en lui même.
Une fois le jeu lancer, le joueur ne peut plus modifier la grille.

   Le jeu va alors rentrer dans le cœur du programme : 
le Laser va alors se déplacer en fonction de la direction vers laquelle il pointe (Gauche,Droite,Bas,Haut).
Il va tester le contenu de la Case juste devant lui pour vérifier si il peut s'y déplacer ( méthode touch() de Case).
Ensuite, s'il peut s'y déplacer, il doit savoir sur quelle case il doit se déplacer ( méthode posNextMove() ).
Enfin l'Echiquier échange les 2 objets (le Laser et la Case ) et doit redessiner l'Echiquier.

   Le jeu se termine si le Laser ne peut plus se déplacer ( méthode touch() = false ) et doit tester si la Cible est atteinte (pour l'instant pas le cas).