## CameraFollow

Permet d'avoir la caméra qui suit le joueur sur l'axe Y

```
using UnityEngine;

public class CameraFollow : MonoBehaviour
{
    public GameObject monkey;
    public Vector3 postOffset;

    private Vector3 velocity;

    void Update()
    {
        transform.position = new Vector3(transform.position.x, (monkey.transform.position.y + 1), transform.position.z);
    }
}

```

(mettre le script sur la caméra par la suite)

## MonkeyTeleportSide

Permet de passer de gauche à droite et de droite à gauche quand le singe va sur les côtés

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

(mettre le script sur le joueur par la suite)