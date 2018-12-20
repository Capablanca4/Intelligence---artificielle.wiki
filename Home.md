Welcome to the Intelligence---artificielle wiki!

Voici une petite page contenant l'essentiel des choses à savoir sur le projet .
N'hésiter pas à y ajouter des pages ou des informations supplémentaires afin d'améliorer la compréhension des autres membres.

Si vous repérez une erreur ou un changement important à apporter au code il serait agréable que vous créerez une issues dans le projet 



Descriptif rapide de comment fonctionne le projet :

   Quand le programme ce lance le joueur entre dans un mode de sélection ou il peut cliquer à l'écran pour interagir avec les objets ( faire apparaitre des miroirs ...) puis il clique sur démarrer pour lancer le jeu en lui même.
Une fois le jeu lancer ces actions à l'écran ne sont plus prise en compte.

   Le jeu va alors rentrer dans le coeur du programme : 
le Laser va alors se déplacer en fonction de la direction vers laquel il pointe (Gauche,Droite,Bas,haut).
Il va tester le contenue de la Case juste devant lui pour vérifier si il peut s'y déplacer ( méthode touch() de Case).
Ensuite si il peut s'y déplacer il doit savoir sur quelle case il doit se déplacer ( méthode posNextMove() ).
Enfin l'Echiquier échange les 2 objets (le Laser et la Case ) et doit redessiner l'Echiquier.

   Le jeu se termine si le Laser ne peut plus se déplacer ( méthode touch() = fasle ) et doit tester si la Cible est atteinte (pour l'instant pas le cas).