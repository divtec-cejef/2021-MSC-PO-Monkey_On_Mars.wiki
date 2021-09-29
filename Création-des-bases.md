## Entrée dans la scène principale
Le jeu sera fait grâce à Unity 2D, je vous conseille de regarder les tutos de cette personne, c'est ma principale source et c'est très bien expliqué, il vous montrera les bases et comment faire un jeu de plateforme de A à Z : [TUTO Unity 2D](https://www.youtube.com/watch?v=Y3-iYIs16TI&t=11s)

Avant de commencer, il vaut mieux avoir ces dossiers triés, donc créer un dossier import, scène, script, ou autre en cas de besoin.

Pour commencer, il faut placer une scène qui va nous permettre de mettre tous nos objets et également notre jeu par la suite, pour cela il faut juste aller dans "file" et "new scene".

Ensuite, il faudra placer les bases, comme le sol, ces objets principaux, le personnage, pour pouvoir leur mettre des hitbox (zone de collision).

![écran jeu](https://github.com/divtec-cejef/2021-MSC-PO-Monkey_On_Mars/blob/main/Images/%C3%A9cran%20arriv%C3%A9.PNG)

Pour mettre des hitbox, nous devons cliquer sur l'élément voulu. Cliquer sur "add component" et ajouter "Box Collider 2D".
Ensuite, nous pouvons définir la taille des hitbox comme bon nous semble.

Après, vous devez faire des "GroundCheck". Vous allez cliquer sur le cube en haut à droite et prendre deux icones pour les mettre aux pieds du joueur (qui va servir à détecter si il touche le sol ou non). Il faut ensuite mettre les deux icones dans le singe (en haut à gauche) et sélectionner, pour chaque GroundCheck, "monkey" en haut à droite.


## Déplacement principal du joueur
Pour cela, vous devrez créer des scripts, en faisant clique droit sur votre dossier script, "create", "C# Script" car oui le script sera écrit en C# et avec l'application Visual Studio 2019, et n'oubliez pas de donner un nom compréhensible au script car il y en aura beaucoup d'autre par la suite.

### Dans le script

Ce script permet de gérer les mouvements du joueur (gauche droite, saut, gravité) mais également de bloquer les sauts à un maximum de 3 sauts.

```
using UnityEngine;

public class PlayerMovement : MonoBehaviour
{
    //initialisation des variables
    public float moveSpeedPlayer;
    public float jumpForce;
    public int numberJump;

    public Transform groundCheckLeft;
    public Transform groundCheckRight;
    public float groundCheckRadius;
    public LayerMask collisionLayers;

    public bool isJumping;
    public bool isGrounded;

    public Rigidbody2D rb;
    private Vector3 velocity = Vector3.zero;
    private float horizontalMovement;

    public GameObject plateformeClonable;
    public bool clonePlateforme;
    public bool firstJump = false;
    public Transform transformMe;
    public Transform transformPalm;
    public GameObject monkey;

    public Animator animator;
    public SpriteRenderer spriteRenderer;

    public int nombreInsert;

    public Transform posY;
    public float posMax;
    
    void Update()
    {
        //initialise le "isGrounded" pour savoir quand est-ce que le personne touche le sol
        isGrounded = Physics2D.OverlapCircle(groundCheckRight.position, groundCheckRadius, collisionLayers) || Physics2D.OverlapCircle(groundCheckLeft.position, groundCheckRadius, collisionLayers);

        //initialise variable pour les mouvement gauche droite
        horizontalMovement = Input.GetAxis("Horizontal") * moveSpeedPlayer * Time.deltaTime;

        //test si le bouton de saut est press� ou non
        if (Input.GetButtonDown("Jump"))
        {
            //compte le nombre de fois que la touche pour sauter est press�e
            nombreInsert++;
        }
    }

    void FixedUpdate()
    {
        //lance ce qu'il faut pour que le joueur se d�place de gauche � droite
        MovePlayer(horizontalMovement);

        Flip(rb.velocity.x);

        animator.SetFloat("speed", rb.velocity.x);
        float characterVelocity = Mathf.Abs(rb.velocity.x);
    }

    void MovePlayer(float _horizontalMovement)
    {
        Vector3 targetVelocity = new Vector2(_horizontalMovement, rb.velocity.y);
        rb.velocity = Vector3.SmoothDamp(rb.velocity, targetVelocity, ref velocity, .05f);

        //si il touche le sol
        if (isGrounded == true)
        {
            //remet la variable du nombre de saut � 0
            numberJump = 0;

            if (clonePlateforme == false)
            {
                if (monkey.transform.position.y >= transformMe.position.y)
                {
                    if (firstJump == true)
                    {
                        if (MovePlateforme.test == true)
                        {

                            //clone une plateforme quand il touche le sol
                            GameObject clone;
                            clone = Instantiate(plateformeClonable, new Vector3(transformPalm.position.x * (-100), transformMe.position.y - (float)0.6, transformMe.position.z), transform.rotation);
                            clonePlateforme = true;
                        }
                    }
                }
            }
        }

        //mets posMax au minimum au d�but de la partie
        if (isGrounded == true)
        {
            posMax = -5;
        }

        //si il est en l'air l'animation du jetpack se lance
        if (isGrounded == false)
        {
            animator.SetBool("IsInAir", true);
            posMax = posY.transform.position.y;
        }
        //sinon l'animation s'arr�te
        else
        {
            animator.SetBool("IsInAir", false);
            animator.SetFloat("speed", rb.velocity.x);
        }
        
        //pour ne pas qu'il rebondisse
        if (numberJump == 1)
        {
            firstJump = true;
        }   

        if (numberJump != 0)
        {
            clonePlateforme = false;
        }

        //pour que le singe ne rebondisse pas
        if (nombreInsert < 1)
        {
            isJumping = false;
        }
        else
        {
            isJumping = true;
            nombreInsert = 0;
        }

        //si le joueur touche le sol
        if (isGrounded == true)
        {
            
            //si le bouton de saut est press�
            if (isJumping == true)
            {
                //fait un saut
                jumpForce = 600;
                rb.AddForce(new Vector2(0f, jumpForce));
                isJumping = false;
                numberJump = 1;
                
            }
        }
    }

    //sert � g�rer si les gizmos touchent une zone de colision ou non
    private void OnDrawGizmos()
    {
        Gizmos.color = Color.red;
        Gizmos.DrawWireSphere(groundCheckLeft.position, groundCheckRadius);
        Gizmos.DrawWireSphere(groundCheckRight.position, groundCheckRadius);
    }

    //retourne le personnage si il va en positif ou en n�gatif sur l'axe x
    void Flip(float _velocity)
    {
        if (_velocity > 0.1f)
        {
            //spriteRenderer.flipX = false;
            monkey.transform.eulerAngles = new Vector3(0, 0, 0);
        }
        else if (_velocity < -0.1f)
        {
            //spriteRenderer.flipX = true;
            monkey.transform.eulerAngles = new Vector3(0, 180, 0);
        }
    }
}
```

Des commentaires sont là pour expliquer le code, mais je vous conseille comme dit précédemment d'aller voir les tutos de [TUTO Unity FR](https://www.youtube.com/channel/UCJRwb5W4ZzG43J5_dViL6Fw).

Ensuite, quand le script est fini, il faut le glisser en haut à gauche dans l'objet désiré (notre joueur) puis le script va s'afficher dans notre joueur (à droite).
Finalement glissez votre GameObject (le joueur) dans le script.