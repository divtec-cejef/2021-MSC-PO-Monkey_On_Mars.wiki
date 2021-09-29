Dès que le singe se pose sur la plateforme qui est contrôlée par le Leap Motion, la plateforme va se fixer sur l'écran de jeu et une nouvelle plateforme va être contrôlée par le Leap Motion. (ce script sera sur le script "PlayerMouvement")
```
//mets posMax au minimum au début de la partie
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
        //sinon l'animation s’arrête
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
            
            //si le bouton de saut est pressé
            if (isJumping == true)
            {
                //fait un saut
                jumpForce = 600;
                rb.AddForce(new Vector2(0f, jumpForce));
                isJumping = false;
                numberJump = 1;
                
            }
        }
```