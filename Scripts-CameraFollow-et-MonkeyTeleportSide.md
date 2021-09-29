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

![MonkeyTeleporteSide](https://github.com/divtec-cejef/2021-MSC-PO-Monkey_On_Mars/blob/main/Images/script%20MonkeyTeleporteSide.PNG)

(mettre le script sur le joueur par la suite)