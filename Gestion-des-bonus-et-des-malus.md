# Bonus
## Ajout des points au score
Nous avons commencé par réaliser un script pour que les pièces en or nous rapportent 75 points lorsque le jeu détecte une collision entre le joueur et la pièce.

```
using UnityEngine;

public class GetCoin : MonoBehaviour
{
    static public int PointsCoins;

    private void OnTriggerEnter2D(Collider2D collision)
    {
        //si il touche la piece 
        if (collision.CompareTag("Coin"))
        {
            //incrèmente de 75
            PointsCoins += 75;
        }
    }
}

```
***
## Disparition de la pièce
Deuxième, nous avons réalisé un autre script pour que la pièce touchée par le joueur disparaisse lors de la collision.

```
using UnityEngine;

[RequireComponent(typeof(AudioSource))]
public class RemoveCoin : MonoBehaviour
{
    //AudioSource source;
    public AudioClip sound;
    void Start()
    {
        //source = GameObject.FindObjectOfType<AudioSource>();
    }
    private void OnTriggerEnter2D(Collider2D collision)
    {
        if (collision.CompareTag("Player"))
        {
            //source.Play();
            AudioSource.PlayClipAtPoint(sound, transform.position);
            Destroy(gameObject);
        }
    }
}
```
***

## Apparition aléatoire de la pièce
Pour le dernier script en lien avec la pièce, nous avons fait un script pour la pièce ait une position sur l'axe des X aléatoire comprise entre les valeurs visibles à l'écran.

```
using UnityEngine;

[RequireComponent(typeof(AudioSource))]
public class RemoveCoin : MonoBehaviour
{
    //AudioSource source;
    public AudioClip sound;
    void Start()
    {
        //source = GameObject.FindObjectOfType<AudioSource>();
    }
    private void OnTriggerEnter2D(Collider2D collision)
    {
        if (collision.CompareTag("Player"))
        {
            //source.Play();
            AudioSource.PlayClipAtPoint(sound, transform.position);
            Destroy(gameObject);
        }
    }
}
```

# Malus
## Suppression des points au score
Nous avons commencé par réaliser un script pour que les malus nous fassent perdre 50 points lorsque le jeu détecte une collision entre le joueur et le montre ou le vaisseau.

```
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class LoseVaisseau : MonoBehaviour
{
    static public int LosePoints;
    private void OnTriggerEnter2D(Collider2D collision)
    {
        if (collision.CompareTag("Vaisseau"))
        {
            LosePoints += 50;
        }

        else if (collision.CompareTag("Ghost"))
        {
            LosePoints += 50;
        }
    }
}
```
***
## Disparition du malus
Deuxième, nous avons réalisé un autre script pour que le malus touché par le joueur disparaisse lors de la collision.

```
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.UI;

[RequireComponent(typeof(AudioSource))]
public class RemoveVaisseau : MonoBehaviour
{
    public AudioClip sound;
    public ParticleSystem particleSystem;
    private bool readyForDestroy = false;
    
    IEnumerator particlePlay()
    {
        particleSystem.Play();

        yield return new WaitForSecondsRealtime((float)0.3);

        Destroy(gameObject);

    }
    private void OnTriggerEnter2D(Collider2D collision)
    {
        if (collision.CompareTag("Player"))
        {
            AudioSource.PlayClipAtPoint(sound, transform.position);
            StartCoroutine(particlePlay());
        }
    }
}
```
***

## Apparition du vaisseau
Le vaisseau spawn à la position posée et se déplace de gauche à droite.

```
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class SpawnVaisseau : MonoBehaviour
{

    public GameObject vaisseauClonable;
    public bool cloneVaisseau;
    private float random;
    public Transform transformVaisseau;
    //clone un vaisseau
    private GameObject clone;
    public float timeRemaining = 3;
    public bool timerIsRunning = false;


    void Start()
    {
        // Starts the timer automatically
        timerIsRunning = true;

        if (cloneVaisseau == false)
        {

            random = Random.Range((float)-9.20, 9);
            clone = Instantiate(vaisseauClonable, new Vector3(random, transformVaisseau.position.y, transformVaisseau.position.z), transform.rotation);
            cloneVaisseau = true;
        }

    }

    void Update()
    {
        cloneVaisseau = false;
        if (timerIsRunning)
        {
            if (timeRemaining > 0)
            {
                timeRemaining -= Time.deltaTime;
                DisplayTime(timeRemaining);
            }
            else
            {
                Destroy(clone);
                if (cloneVaisseau == false)
                {

                    random = Random.Range((float)-9.20, 9);
                    clone = Instantiate(vaisseauClonable, new Vector3(random, transformVaisseau.position.y, transformVaisseau.position.z), transform.rotation);
                    cloneVaisseau = true;
                }

                timeRemaining = 3;
                //Mettre false pour arreter la boucle au bout d'une fois
                timerIsRunning = true;
            }
        }
    }

    void DisplayTime(float timeToDisplay)
    {
        timeToDisplay += 1;

        float minutes = Mathf.FloorToInt(timeToDisplay / 60);
        float seconds = Mathf.FloorToInt(timeToDisplay % 60);

       
    }
}
```
***

## Apparition aléatoire du vaisseau
Nous avons utilisé le même script que pour la pièce ait une position sur l'axe des X aléatoire comprise entre les valeurs visibles à l'écran.

```
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class RandomCoin : MonoBehaviour
{
    public GameObject coinClonable;
    public bool cloneCoin;
    private float random;
    public Transform transformCoin;
    //clone une pièce
    private GameObject clone;


    
    void Start()
    {
        
        if(cloneCoin == false)
        {

            random = Random.Range((float)-9.20, 9);
            clone = Instantiate(coinClonable, new Vector3(random, transformCoin.position.y, transformCoin.position.z), transform.rotation);
            cloneCoin = true;
        }

    }

}
```
***

## Apparition aléatoire de l'ovni
```
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class RandomGhost : MonoBehaviour
{
    public GameObject ghostClonable;
    public bool cloneGhost;
    private float random;
    public Transform transformGhost;
    //clone une pièce
    private GameObject clone;


    
    void Start()
    {
        
        if(cloneGhost == false)
        {

            random = Random.Range((float)-9.20, 9);
            clone = Instantiate(ghostClonable, new Vector3(random, transformGhost.position.y, transformGhost.position.z), transform.rotation);
            cloneGhost = true;
        }

    }

}
```

## Déplacement gauche/droite du vaisseau
Pour rendre réaliste et plus difficile le vaisseau, nous lui avons rendu la possibilité de se déplacer de gauche à droite de l'écran.

```
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class VaisseauMoving : MonoBehaviour {

    public GameObject vaisseau;
    public float speed = 2;
    public bool MoveRight;

    void Update()
    {
        //si MoveRight est coché
        if (MoveRight)
        {
            //le vaisseau tourne à droite
            transform.Translate((float)1.2 * Time.deltaTime * speed , 0,0);
            transform.localScale = new Vector2 ((float)0.6,(float)0.6);
        }
        //sinon il tourne à gauche
        else
        {
            transform.Translate((float)-1.2 * Time.deltaTime * speed , 0,0);
            transform.localScale = new Vector2 ((float)-0.6,(float)0.6);
        }

        //si il va à la position -9 en x il tourne à droite
        if (vaisseau.transform.position.x <= -9)
        {
            MoveRight = true;
        }
        //si il va à la position 9 en x il tourne à gauche
        else if (vaisseau.transform.position.x >= 9)
        {
            MoveRight = false;
        }
    }
}
```
***

## Déplacement haut/bas de l'ovni
Pour le monstre, nous avons fait pour qu'il monte et redescende un peu afin de rendre réaliste.

```
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class RobotMoving : MonoBehaviour
{
    public GameObject robotVolant;
    public bool MoveTop;
    public float premierePositionRobot;

    void Update()
    {
        if (premierePositionRobot == 0)
        premierePositionRobot = robotVolant.transform.position.y;
        if (MoveTop)
        {
            transform.Translate(0 ,(float)0.02,0);
            transform.localScale = new Vector2 ((float)0.5,(float)0.5);
        }
        else
        {
            transform.Translate(0 , (float)-0.02,0);
            transform.localScale = new Vector2 ((float)-0.5,(float)0.5);
        }
        if (robotVolant.transform.position.y <= premierePositionRobot - 10)
        {
            MoveTop = true;
        }
        else if (robotVolant.transform.position.y >= premierePositionRobot + 10)
        {
            MoveTop = false;
        }
    }
    
}
```
***

## Déplacement de la météorite 
```
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class MeteorMoving : MonoBehaviour
{
    public GameObject meteorVolant;
    public GameObject monkey;
    public bool MoveTop;
    public float premierePositionRobot;

    void Update()
    {
        if (meteorVolant.transform.position.y <= monkey.transform.position.y + 25)
        {
            if (premierePositionRobot == 0)
                premierePositionRobot = meteorVolant.transform.position.y;

            transform.Translate((float)-0.1, (float)-0.1, 0);
            transform.localScale = new Vector2((float)-0.5, (float)0.5);

            if (meteorVolant.transform.position.y <= premierePositionRobot - 40)
            {
                Destroy(meteorVolant);
            }
        }
    }
    
}
```






