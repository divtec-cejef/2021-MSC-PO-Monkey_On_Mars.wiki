## script vaisseauMoving
Permet de déplacer le vaisseau et de le retournez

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

## script monkeyTeleportSide
Permet au singe de se téléporter de gauche à droite et inversement

```
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class MonkeyTeleportSide : MonoBehaviour
{
    //initialisation des variables
    public GameObject monkey;
    public Vector3 postOffset;
    private Vector3 velocity;
    public int pointsJoueur;

    void Update()
    {
        //si le singe va à moins que -11.30 dans l'axe X
        if (monkey.transform.position.x < (float)-11.30)
        {
            //il se téléporte à droite
            monkey.transform.position = new Vector3((float)11.26, monkey.transform.position.y, 0);
        }
        //si le singe va à plus que 11.26 dans l'axe X
        if (monkey.transform.position.x > (float)11.26)
        {
            //il se téléporte à gauche
            monkey.transform.position = new Vector3((float)-11.30, monkey.transform.position.y, 0);
        }
    }
}
```

## script getCoin
Permet d'ajouter des points au joueur quand il prend une pièce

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

## script decorFollow
Permet que le décor suive le joueur avec un décalage

```
using UnityEngine;

public class DecorFollow : MonoBehaviour
{
    //initialisation des variables
    public GameObject monkey;
    public Vector3 postOffset;
    private Vector3 velocity;
	private float DividendeBackground;
    //position du backgroung
    public Transform transformBackgroung;
    void Update()
    {
        //si il arrive au dessus de -0.65
        if (monkey.transform.position.y >= -0.65)
        {
            DividendeBackground = monkey.transform.position.y / 6;
            //donne la même position au décor que le singe sur la position X
            transform.position = new Vector3(transform.position.x, ((monkey.transform.position.y + 23) - DividendeBackground), transform.position.z);
        }
    }
}

```

