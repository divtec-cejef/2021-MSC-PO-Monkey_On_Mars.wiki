# Création de scènes

Il faudra commencer par créer un dossier "scene" et mettre toutes vos scènes là dedans.

Faire clique droit sur le dossier, create, scene.

Ensuite il faudra créer les boutons, libellés et texte view.
Pour ce fait, il faut faire clique droit, UI, button, qui va créer le bouton et également un canvas.
Un canvas est l'ensemble des boutons, libelles,... qu'il y a dans la scène et comment ils seront affichés.

# Création scripts
Les scripts seront surement modifiés par la suite car on n'a pas encore introduit la base de données.

## Script SwitchToGameScene

Ce script sert à changer de scène pour aller sur la scène de jeu.

```
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.UI;
using UnityEngine.SceneManagement;

public class SwitchToGameScene : MonoBehaviour
{
    //initialisation des variables
    public GameObject GroupName;
    static public string groupeName;

    public void playGame()
    {

        //r�cup�re la valeur du champ text GroupeName
        groupeName = GroupName.GetComponent<Text>().text;

        //charge la scene de jeu (quand on appuiera sur le bouton)
        SceneManager.LoadScene("Game");
    }
}
```

Ensuite le script fini, mettre le script dans Canvas puis Canvas dans le bouton (à droite dans l'onglet button, on clic) puis sélectionner SwitchToMainMenu, playGame(). Et faire de même pour les autres scripts si besoin.

![Params](https://github.com/divtec-cejef/2021-MSC-PO-Monkey_On_Mars/blob/main/Images/param%20on%20click.png)

## Script StartEndMenu

Lancer le menu de fin quand le joueur arrive sur la plateforme.

![Script StartEndMenu](https://github.com/divtec-cejef/2021-MSC-PO-Monkey_On_Mars/blob/main/Images/script%20StartEndMenu.PNG)

## Script Timer

Il faudra d'abord placer un champ texte, puis on pourra le modifié ensuite suite grâce à ce script.
Chaque seconde il décrémente le timer de 1 puis lancer le menu de fin si le compteur arrive à 0.

![Script Timer](https://github.com/divtec-cejef/2021-MSC-PO-Monkey_On_Mars/blob/main/Images/script%20Timer.PNG)

## Script SwitchToMainMenu

Quand on clique sur le bouton restart, le menu du début se lance.

![Script SwitchToMainMenu](https://github.com/divtec-cejef/2021-MSC-PO-Monkey_On_Mars/blob/main/Images/script%20SwitchToMainMenu.PNG)
