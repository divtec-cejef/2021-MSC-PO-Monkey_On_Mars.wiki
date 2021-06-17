# Leap Motion
## Connexion du Leap Motion au PC
1. Télécharger "Leap Motion Controller" [Leap Motion Controller](https://developer.leapmotion.com/sdk-leap-motion-controller)
2. Brancher le Leap Motion au PC avec l'un des câbles USB fournis.
3. Décompresser le dossier téléchargé.
4. Exécuter l'application dans ce même dossier.

**Le Leap Motion est maintenant connecté et détectable depuis Unity**

## Ajouter le Leap Motion dans un projet Unity
1. Télécharger les assets Unity pour le Leap Motion [Leap Motion Assets Unity](https://developer.leapmotion.com/unity)
2. Décompresser le dossier téléchargé.
3. Importer les assets sur Unity.
4. Placer la scène(Hands_Viewer_Demo) du Leap Motion dans la hiérarchie du projet.
5. Ajout du code pour le déplacement d'une plateforme à l'aide de la position de la main.
Nous avons réalisé le code suivant:
![Code MovePlateforme](https://github.com/divtec-cejef/2021-MSC-PO-Monkey_On_Mars/blob/main/Images/code-movePlateforme.png)

Ce code récupère les valeurs "X" de la position de la main détectée par le Leap Motion et déplace la plateforme en fonction des coordonnée de la main.

Le script est ajouté à l'objet "plateforme" et l'on passe en paramètre la position de la main (le Component "Transform" du R_plam)  et la position de la plateforme (le Component "Transform" de la plateforme).