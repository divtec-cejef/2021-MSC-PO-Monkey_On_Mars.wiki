# Leap Motion
## Connexion du Leap Motion au PC
1. Télécharger "[Leap Motion Controller](https://developer.leapmotion.com/sdk-leap-motion-controller)"
**Il faudra certainement vous créez un compte pour le télécharger**
2. Brancher le Leap Motion au PC avec l'un des câbles USB fournis.
3. Décompresser le dossier téléchargé.
4. Exécuter l'application dans ce même dossier.

**Le Leap Motion est maintenant connecté et détectable depuis Unity**

## Ajouter le Leap Motion dans un projet Unity
1. Télécharger les assets Unity pour le Leap Motion [Leap Motion Assets Unity](https://github.com/divtec-cejef/2021-MSC-PO-Monkey_On_Mars/tree/main/Leap.Motion.Unity.Modules.4.7.1/Leap.Motion.Unity.Modules.4.7.1) (cliquer un à un sur les fichiers et presser "download" un peu à droite
2. Décompresser le dossier téléchargé (si téléchargé en zip).
3. Importer les assets sur Unity. ![import Asset](https://github.com/divtec-cejef/2021-MSC-PO-Monkey_On_Mars/blob/main/Images/import%20asset.png)
4. Double clic sur (Hands_Viewer_Demo) du Leap Motion dans la hiérarchie du projet. ![scène](https://github.com/divtec-cejef/2021-MSC-PO-Monkey_On_Mars/blob/main/Images/JeSaisPasss.png)
5. Créer un dossier "import" dans Asset
6. Importer l'image en PNG que vous souhaitez déplacer avec la main et après la glisser sur la scène pour qu'elle s'affiche
7. Ajout du code pour le déplacement d'un objet à l'aide de la position de la main. (Nommer le fichier "MoveObject") ![Création script](https://github.com/divtec-cejef/2021-MSC-PO-Monkey_On_Mars/blob/main/Images/cr%C3%A9ation%20script.png)
Nous avons réalisé le code suivant:

```
using System.Collections;
using System;
using System.Collections.Generic;
using UnityEngine;
using Leap;

public class MoveObject : MonoBehaviour
{


    //position de la main du leap motion
    public Transform transformPalm;

    //position de la plateforme avec la main du leap motion
    public Transform transformMe;

    void Start()
    {
        
    }

    void Update()
    {
        
        //pour que la plateforme suive la main * 100 pour augmenter la distance de déplacement gauche droite
        transformMe.position = new Vector3(transformPalm.position.x * (-100), transformMe.position.y, transformMe.position.z);


        
    }
}    
```


Ce code récupère les valeurs "X" de la position de la main détectée par le Leap Motion et déplace l'objete en fonction des coordonnée de la main.

Lancer le jeu avec le bouton triangulaire au milieu en de l'écran.

Placer votre main gauche au dessus du Leap Motion à une vingtaine de centimètres.
Vous verrez à gauche un élément devenir blanc déplier le et vous trouverez le "R_Palm" ou "L_Palm".
![main](https://github.com/divtec-cejef/2021-MSC-PO-Monkey_On_Mars/blob/main/Images/mainAffichage.png)

Puis arrêter le avec le même bouton que pour lancer.

Le script est a ajouter à l'objet que vous avez ajouté et l'on passe en paramètre la position de la main (le Component "Transform" du R_palm)  et la position de l'objet que vous avez placé (le Component "Transform" de l'objet), un drag and drop suffit.

![paramètre position](https://github.com/divtec-cejef/2021-MSC-PO-Monkey_On_Mars/blob/main/Images/script.png)

Si tout est OK, quand vous pressez sur "Scene" au lieu de "Game" au haut un peu à gauche

# Problème

* Dans le script qui cause problème, supprimer la condition du "if" (pas tout le "if" juste la condition qui pose problème) qui est obsolète (elle y est 3fois normalement).
* Double clic sur le message d'erreur dans la console pour accéder au script et à la ligne qui pose problème