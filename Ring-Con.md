# Ring-Con
## Connexion du Ring-Con au PC
1. Appuyer sur le bouton qui se trouve sur le côté du Joy-Con.
2. Aller dans les paramètres Bluetooth et ajouter le Joy-Con.
3. Installer [Ring-Con Driver](https://github.com/ringrunnermg/Ringcon-Driver)
4. Installer [reWASD](https://www.rewasd.com/blog/post/rewasd-xbox-360-controller-emulator-macro-controller#:~:text=To%20create%20a%20macro%20controller,forget%20to%20unmap%20the%20button.)

### Ring-Con Driver
Ring-Con Driver nous permettra une fois le Joy-Con assemblé au Ring-Con de simuler une manette de XBOX360.
Au moment de cliquer sur "start" il faut que le Ring-Con soit vertical.
Il ne faut changer aucun paramètre, il faut juste cliquer sur "start". 

![Interface application Ring-Con Driver](https://github.com/divtec-cejef/2021-MSC-PO-Monkey_On_Mars/blob/main/Images/ring-con_driver.png)

***


### reWASD
reWASD nous permettra créer des macros sur l’émulation de la manette XBOX360 en touche clavier.

![Interface logiciel reWASD](https://github.com/divtec-cejef/2021-MSC-PO-Monkey_On_Mars/blob/main/Images/reWASD.png)

## Comment déplacer le personnages avec le Ring-Con
Pour faire bouger le personnage à l'aide du Ring-Con c'est très facile. Il suffit simplement de configurer les touches clavier que nous avons choisi de mettre aux macros définies dans l'application reWASD.
Nous avons choisi de mettre la touche "a" pour aller à gauche, la touche "d" pour aller à droite et la touche "space" pour sauter.

Comment définir ses touches personnalisées dans l'application Unity.
1. Se rendre dans l'onglet "edit" en haut à gauche de l'écran.
2. Ensuite, allez dans le sous-chapitre "Project Settings...".
3. Une fois la fenêtre "Project Settings" ouverte, sélectionner la catégorie "Input Manager".
4. Choisissez la sous-catégorie "Horizontal" et nous avons défini les valeurs suivantes pour les mouvements horizontaux:
(Nous avons changé uniquement les valeurs "Negative, Postive, alt Negative, alt Positive Button")
![Paramètres mouvements horizontaux](https://github.com/divtec-cejef/2021-MSC-PO-Monkey_On_Mars/blob/main/Images/FEN_Project-Settings-hor.png)

5. Puis ouvrez l'autre sous-catégorie "Jump". Pour le jump, nous avons défini seulement une valeur:
(Nous avons changé uniquement les valeurs "Postive Button")
![Paramètres pour le saut](https://github.com/divtec-cejef/2021-MSC-PO-Monkey_On_Mars/blob/main/Images/FEN_Project-Settings-jump.png) 
