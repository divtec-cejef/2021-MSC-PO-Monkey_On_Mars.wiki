## entré dans la scène principale
le jeu serra fait grâce à Unity 2D, je vous conseil de regarder les tuto de cette personne, c'est ma principale source et c'est très bien expliqué, il vous montrera les base et comment faire un jeu de plateforme de A à Z : https://www.youtube.com/watch?v=Y3-iYIs16TI&t=11s

avant de commencer, il vos mieux avoir ces dossier trié, donc créer un dossier import, scene, script, ou autre en cas de besoin.

Pour commencer il faut d'abord placer une scène qui va nous permettre des mettre tout nos objet et également notre jeu par la suite, pour cela il faut juste aller dans "file" et "new scene".

ensuite il faudra placer les bases, comme le sol, ces objet principale, le personnage, pour pouvoir leur mettre des hitbox (zone de collision).

![écran jeu](https://github.com/divtec-cejef/2021-MSC-PO-Monkey_On_Mars/blob/main/Images/%C3%A9cran%20arriv%C3%A9.PNG)

pour mettre des hitbox nous devons cliquer sur l'élément voulu, cliquer sur "add component" et ajouter "Box Colider 2D".
ensuite nous pouvons définir la taille des hitbox comme bon nous semble.

Ensuite vous devez faire des "GroundChek", vous aller cliquer sur le cube en haut à droite et prendre deux icon pour les mettre haut pied du joueur (qui va servir à détecter sur ça touche le sol ou non). il faut qui ensuite mettre les deux icon dans le singe (en haut à gauche) et sélectionné ,pour chaque GroundChek, "monkey" en haut à droite


## déplacement principale du joueur
pour cela vous devrez créer des scripts, en faisant clique droit sur votre dossier scrpit, "create", "C# Script" car oui le code serra coder en C# et avec l'application visual studio 2019, et n'oublier pas de donner un nom compréhensible au script car il y en aura beaucoup d'autre par la suite.

### dans le script

dans ce script, il les mouvements du joueur (gauche droite, saut, gravité) mais également permet de bloquer les saut à maximum 3 saut.

![script playerMouvement partie 1](https://github.com/divtec-cejef/2021-MSC-PO-Monkey_On_Mars/blob/main/Images/script%20PlayerMouvement%201.PNG)
![script playerMouvement partie 2](https://github.com/divtec-cejef/2021-MSC-PO-Monkey_On_Mars/blob/main/Images/script%20PlayerMouvement%202.PNG)

des commentaires sont la pour expliquer le code, mais je vous conseil comment dis précédemment d'aller voir les tuto de TUTO UNITY FR.

Ensuite, quand le script est finit, il faut le glisser en haut à gauche dans l'objet désiré (notre joueur) puis le script va s'affiche dans notre joueur (à droite).
Finalement glissez votre Objet (le joueur) dans le script.