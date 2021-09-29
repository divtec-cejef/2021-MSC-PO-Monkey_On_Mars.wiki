# Leap Motion
## Connexion du Leap Motion au PC
1. Télécharger "[Leap Motion Controller](https://developer.leapmotion.com/sdk-leap-motion-controller)"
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
![Code MovePlateforme](https://github.com/divtec-cejef/2021-MSC-PO-Monkey_On_Mars/blob/main/Images/code-movePlateformeV2.png)
`using System.Collections;
using System;
using System.Collections.Generic;
using UnityEngine;
using Leap;

public class MovePlateforme : MonoBehaviour
{
    Rigidbody2D m_Rigidbody;
    float m_Speed;
    public GameObject monkey;
    float posPlateforme;

    public Transform groundCheckLeft;
    public Transform groundCheckRight;
    public float groundCheckRadius;
    public LayerMask collisionLayers;

    public static bool test;

    //position de la main du leap motion
    public Transform transformPalm;

    //position de la plateforme avec la main du leap motion
    public Transform transformMe;

    void Start()
    {
        //Fetch the Rigidbody component you attach from your GameObject
        m_Rigidbody = GetComponent<Rigidbody2D>();
        //Set the speed of the GameObject
        m_Speed = 10.0f;
    }

    void Update()
    {
        //initialise le "isGrounded" pour savoir quand est-ce que le personne touche le sol
        test = Physics2D.OverlapCircle(groundCheckRight.position, groundCheckRadius, collisionLayers) || Physics2D.OverlapCircle(groundCheckLeft.position, groundCheckRadius, collisionLayers);
        Debug.Log(test);

        //pour que la plateforme suive le singe avec un espace de 5
        //transformMe.position = new Vector3(transformPalm.position.x * (-100), monkey.transform.position.y - 2, transformMe.position.z);

        posPlateforme = monkey.transform.position.y;

        //print(posPlateforme);
        if(monkey.transform.position.y + 2 < transformMe.transform.position.y)
        {
            transformMe.position = new Vector3(transformPalm.position.x * (-100), monkey.transform.position.y - 5, transformMe.position.z);
        }
        else
        {
            if (monkey.transform.position.y <= (transformMe.position.y + 5))
            {
                //la plateforme ne doit pas descendre
                transformMe.position = new Vector3(transformPalm.position.x * (-100), transformMe.position.y, transformMe.position.z);
            }
            else
            {
                transformMe.position = new Vector3(transformPalm.position.x * (-100), monkey.transform.position.y - 5, transformMe.position.z);
            }
        }

        //Nous faisons des calculs pour positionner la plateforme correctement devant l'�cran
        //transformMe.position = new Vector3(transformPalm.position.x * (-100), transformPalm.position.y * 40 + 65, transformMe.position.z);
        
    }
}  
`

Ce code récupère les valeurs "X" de la position de la main détectée par le Leap Motion et déplace la plateforme en fonction des coordonnée de la main.

Le script est ajouté à l'objet "plateforme" et l'on passe en paramètre la position de la main (le Component "Transform" du R_plam)  et la position de la plateforme (le Component "Transform" de la plateforme).