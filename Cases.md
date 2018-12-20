La classe Case est une classe abstraite qui définit la structure du tableau de notre Echiquier

Liste des méthodes:

   Constructeur

      Case(int x,int y,cote) : creer une case placer en x,y sur le Viewer et de coté cote
        !! attention la Case est dessiné à partir de son centre !!

     Case(Point& centre) : la même chose que précedemment

   Accesseur 

      centre() : renvoie une copie de l'emplacement du centre de la Case
      cote() : renvoie une copie de la longueur du coté de la Case ( pas utilisé pour autre chose que les tests )

   Modificateur

      changerCentre(const Point& centre) : change l'emplacement de la Case sur le Viewer 
      !! Attention le Viewport n'est pas pris en compte par la fonction !!
      changerCote(const int cote) :  change la longueur du coté de la Case (pas utilisé)

   Fonction générique des phases définis par défaut

     bool touch(Echiquier& plateau,GameStatut& StatutJeu,int n): activé quand le Laser avance et touche une Case.
     Elle dit si le Laser peut ou non se déplacer sur la Case 
     On la définit par défaut à false car la plupart des objets ne permettent pas au Laser de ce déplacer et de prendre leur place

     coord posNextMoveLaser(Echiquier& plateau) : renvoie les coordonnées de la Case où le Laser va se déplacer
     Par défaut la case renvoie ces propres coord .
     !! Attention les coord correspondent à l'emplacement de la Case dans le tableau contenue dans Echiquier !!

   Fonction gérant les transformations d'objet

     transformation(Echiquier& plateau) : cette fonction va transformer la Case en une autre Case de classe différentes ( ex : une CaseVide en miroirGaucheVersBas )
     !! Attention il est impossible de faire de cette fonction une virtuelle pure !!

    Fonction gérant les dessins dans le Viewer

      void draw(Viewer& fenetre)=0 : Elle dessine une Case à l'écran selon le type de la Case et ces propriétés
      c'est une fonction qui doit absolument être une virtuelle pure ( car c'est la seule qui est virtuelle pure )