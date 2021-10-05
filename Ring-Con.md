# Ring-Con
## Connexion du Ring-Con au PC
1. Appuyer sur le bouton qui se trouve sur le côté du Joy-Con.
2. Aller dans les paramètres Bluetooth et ajouter le Joy-Con.
3. Installer [Ring-Con Driver](https://github.com/divtec-cejef/2021-MSC-PO-Monkey_On_Mars/tree/main/Ringcon.Driver.1.0.1/Release)
4. Installer [reWASD](https://www.rewasd.com/blog/post/rewasd-xbox-360-controller-emulator-macro-controller#:~:text=To%20create%20a%20macro%20controller,forget%20to%20unmap%20the%20button.)

### Ring-Con Driver
Ring-Con Driver nous permettra une fois le Joy-Con assemblé au Ring-Con de simuler une manette de XBOX360.
Au moment de cliquer sur "start" il faut que le Ring-Con soit vertical.
Il ne faut changer aucun paramètre, il faut juste cliquer sur "start". 

![Interface application Ring-Con Driver](https://github.com/divtec-cejef/2021-MSC-PO-Monkey_On_Mars/blob/main/Images/ring-con_driver.png)

***


### reWASD
reWASD nous permettra de créer des macros sur l’émulation de la manette XBOX360 en touche clavier.
Choisir la touche que nous suouhaitons utiliser pour en suite lui affecter la touche clavier que l'on veut.

![Interface logiciel reWASD](https://github.com/divtec-cejef/2021-MSC-PO-Monkey_On_Mars/blob/main/Images/reWASD.png)

## Comment déplacer le personnage avec le Ring-Con
Pour faire bouger le personnage à l'aide du Ring-Con c'est très facile. Il suffit simplement de configurer les touches clavier que nous avons choisi de mettre aux macros définies dans l'application reWASD.
Nous avons choisi de mettre la touche "a" pour aller à gauche, la touche "d" pour aller à droite et la touche "space" pour sauter.

Comment définir ses touches personnalisées dans l'application Unity.
1. Se rendre dans l'onglet "edit" en haut à gauche de l'écran.
2. Ensuite, aller dans le sous-chapitre "Project Settings...".
3. Une fois la fenêtre "Project Settings" ouverte, sélectionner la catégorie "Input Manager".
4. Choisir la sous-catégorie "Horizontal" et nous avons défini les valeurs suivantes pour les mouvements horizontaux:
(Nous avons changé uniquement les valeurs "Negative, Postive, alt Negative, alt Positive Button")
![Paramètres mouvements horizontaux](https://github.com/divtec-cejef/2021-MSC-PO-Monkey_On_Mars/blob/main/Images/FEN_Project-Settings-hor.png)

5. Puis ouvrir l'autre sous-catégorie "Jump". Pour le jump, nous avons défini seulement une valeur:
(Nous avons changé uniquement les valeurs "Postive Button")
![Paramètres pour le saut](https://github.com/divtec-cejef/2021-MSC-PO-Monkey_On_Mars/blob/main/Images/FEN_Project-Settings-jump.png) 

Code pour le déplacement du singe:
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
