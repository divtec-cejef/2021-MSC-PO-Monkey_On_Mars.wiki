![Interface de fin du classement](https://github.com/divtec-cejef/2021-MSC-PO-Monkey_On_Mars/blob/main/Images/classement.png)

Nous reprenons à l'aide de variables globales le nom de l'équipe et le score réalisé. 

# Ajout dans le json
Nous avons mis le nom de l'équipe et le score des joueurs en variables static pour que l'on puisse y accéder plus facilement. Avant d'être ajouté dans le fichier les données sont triées pour les afficher dans l'ordre du score le plus élevé en haut du classement. Nous avons choisi de n'afficher que les 4 premiers scores donc le fichier json n'enregistre que ces 4 là. Au moment d'afficher le classement, les 4 meilleurs scores s'affichent et nous ajoutons en bas le score et le nom de l'équipe présente sur le stand. 

## Ajout nom de l'équipe
Pour la valeur du nom de l'équipe est envoyé au fichier au moment où l'on clique sur le bouton play. 
## Ajout score
Le score des joueurs lui est envoyé au moment ou le timer est terminé et quand la fenêtre pour afficher le classement s'ouvre.
