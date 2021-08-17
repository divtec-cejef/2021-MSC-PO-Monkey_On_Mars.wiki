## Entrée dans la scène principale
Le jeu sera fait grâce à Unity 2D, je vous conseille de regarder les tutos de cette personne, c'est ma principale source et c'est très bien expliqué, il vous montrera les bases et comment faire un jeu de plateforme de A à Z : [TUTO Unity 2D](https://www.youtube.com/watch?v=Y3-iYIs16TI&t=11s)

Avant de commencer, il vaut mieux avoir ces dossiers triés, donc créer un dossier import, scène, script, ou autre en cas de besoin.

Pour commencer, il faut placer une scène qui va nous permettre de mettre tous nos objets et également notre jeu par la suite, pour cela il faut juste aller dans "file" et "new scene".

Ensuite, il faudra placer les bases, comme le sol, ces objets principaux, le personnage, pour pouvoir leur mettre des hitbox (zone de collision).

![écran jeu](https://github.com/divtec-cejef/2021-MSC-PO-Monkey_On_Mars/blob/main/Images/%C3%A9cran%20arriv%C3%A9.PNG)

Pour mettre des hitbox, nous devons cliquer sur l'élément voulu. Cliquer sur "add component" et ajouter "Box Collider 2D".
Ensuite, nous pouvons définir la taille des hitbox comme bon nous semble.

Après, vous devez faire des "GroundCheck". Vous allez cliquer sur le cube en haut à droite et prendre deux icones pour les mettre aux pieds du joueur (qui va servir à détecter si il touche le sol ou non). Il faut ensuite mettre les deux icones dans le singe (en haut à gauche) et sélectionner, pour chaque GroundCheck, "monkey" en haut à droite.


## Déplacement principal du joueur
Pour cela, vous devrez créer des scripts, en faisant clique droit sur votre dossier script, "create", "C# Script" car oui le script sera écrit en C# et avec l'application Visual Studio 2019, et n'oubliez pas de donner un nom compréhensible au script car il y en aura beaucoup d'autre par la suite.

### Dans le script

Ce script permet de gérer les mouvements du joueur (gauche droite, saut, gravité) mais également de bloquer les sauts à un maximum de 3 sauts.

![script playerMouvement partie 1](https://github.com/divtec-cejef/2021-MSC-PO-Monkey_On_Mars/blob/main/Images/script%20PlayerMouvement%201.PNG)
![script playerMouvement partie 2](https://github.com/divtec-cejef/2021-MSC-PO-Monkey_On_Mars/blob/main/Images/script%20PlayerMouvement%202.PNG)

Des commentaires sont là pour expliquer le code, mais je vous conseille comme dit précédemment d'aller voir les tutos de [TUTO Unity FR](https://www.youtube.com/channel/UCJRwb5W4ZzG43J5_dViL6Fw).

Ensuite, quand le script est fini, il faut le glisser en haut à gauche dans l'objet désiré (notre joueur) puis le script va s'afficher dans notre joueur (à droite).
Finalement glissez votre GameObject (le joueur) dans le script.