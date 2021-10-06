# Ring-Con
## Créer un script pour le déplacement du singe:
* Nom du script "PlayerMovement"
```
using UnityEngine;

public class PlayerMovement : MonoBehaviour
{
    public float moveSpeedPlayer;
    public float jumpForce = 1000;
    public bool isJumping = 1000;
    public Rigidbody2D rb;
    private Vector3 velocity = Vector3.zero;
    private float horizontalMovement;

    void Update()
    {
        horizontalMovement = Input.GetAxis("Horizontal") * moveSpeedPlayer * Time.deltaTime * 2;

        if (Input.GetButtonDown("Jump"))
        {
            isJumping = true;
        }
    }

    void FixedUpdate()
    {
        MovePlayer(horizontalMovement);
    }
    void MovePlayer(float _horizontalMovement)
    {
        Vector3 targetVelocity = new Vector2(_horizontalMovement, rb.velocity.y);
        rb.velocity = Vector3.SmoothDamp(rb.velocity, targetVelocity, ref velocity, .05f);
        if(isJumping == true)
        {
            rb.AddForce(new Vector2(0f, jumpForce));
            isJumping = false; 
        }
    }
}
```


* Placer le singe sur l'interface
* Placer une plateforme et juste en dessous du singe
* Sélectionner la caméra et la reculer sur sa position Z
* Ajouter au singe un Rigidbody 2D et un Box Collider 2D et ajouter aussi le script que vous venez de créer au singe
* (Ce sont des components)
* Dans les paramètres du script drag and drop le RigidBody2D du singe dans la variable "rb"
* Ajouter à la plateforme un Box Collider 2D

## Connexion du Ring-Con au PC
1. Appuyer sur le bouton qui se trouve sur le côté du Joy-Con. (Si le pc n'a pas de Bluetooth ça ne marchera pas.)
2. Aller dans les paramètres Bluetooth et ajouter le Joy-Con.
3. Installer [Ring-Con Driver](https://github.com/divtec-cejef/2021-MSC-PO-Monkey_On_Mars/tree/RingCon-Driver) (télécharger la branche en appuyant sur le bouton vert "Code" à droite)
4. Installer [reWASD](https://www.rewasd.com/blog/post/rewasd-xbox-360-controller-emulator-macro-controller#:~:text=To%20create%20a%20macro%20controller,forget%20to%20unmap%20the%20button.) (Peut-être pas possible si connecter au hotspot, se mettre en partage de connexion par câble)

### Ring-Con Driver
Ring-Con Driver nous permettra une fois le Joy-Con assemblé au Ring-Con de simuler une manette de XBOX360.
Au moment de cliquer sur "start" il faut que le Ring-Con soit vertical.
Il ne faut changer aucun paramètre, il faut juste cliquer sur "start". 

![Interface application Ring-Con Driver](https://github.com/divtec-cejef/2021-MSC-PO-Monkey_On_Mars/blob/main/Images/ring-con_driver.png)

***


### reWASD
reWASD nous permettra de créer des macros sur l’émulation de la manette XBOX360 en touche clavier.
Choisir la touche que nous souhaitons utiliser pour en suite lui affecter la touche clavier que l'on veut.

![Interface logiciel reWASD](https://github.com/divtec-cejef/2021-MSC-PO-Monkey_On_Mars/blob/main/Images/reWASD.png)

## Comment déplacer le personnage avec le Ring-Con
Pour faire bouger le personnage à l'aide du Ring-Con c'est très facile. Il suffit simplement de configurer les touches clavier que nous avons choisi de mettre aux macros définies dans l'application reWASD.
Nous avons choisi de mettre la touche "a" pour aller à gauche, la touche "d" pour aller à droite et la touche "space" pour sauter.

Comment définir ses touches personnalisées dans l'application Unity.
1. Se rendre dans l'onglet "edit" en haut à gauche de l'écran.
2. Ensuite, aller dans le sous-chapitre "Project Settings...".
3. Une fois la fenêtre "Project Settings" ouverte, sélectionner la catégorie "Input Manager".
4. Choisir la sous-catégorie "Horizontal" et nous avons défini les valeurs suivantes pour les mouvements horizontaux(celles mises dans reWASD):
(Nous avons changé uniquement les valeurs "Negative, Postive, alt Negative, alt Positive Button")
![Paramètres mouvements horizontaux](https://github.com/divtec-cejef/2021-MSC-PO-Monkey_On_Mars/blob/main/Images/FEN_Project-Settings-hor.png)

5. Puis ouvrir l'autre sous-catégorie "Jump". Pour le jump, nous avons défini seulement une valeur (celle mise dans reWASD):
(Nous avons changé uniquement les valeurs "Postive Button")
![Paramètres pour le saut](https://github.com/divtec-cejef/2021-MSC-PO-Monkey_On_Mars/blob/main/Images/FEN_Project-Settings-jump.png) 

6. Si il ne bouge pas il faudra mettre la valeur 1000 dans les paramètres de "jumpforce" et "de déplacement" à droite de l'écran dans le component du script "PlayerMovement"

