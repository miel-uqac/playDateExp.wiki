# Concept du jeu

Le jeu met en scène une plante grimpante dont l’objectif est de protéger une fleur située à son sommet. Pour survivre, le joueur doit faire grandir la plante le plus haut possible le long d’un mur, tout en évitant des obstacles et en fuyant une montée d’eau continue.

La croissance de la plante est contrôlée par la manivelle du Playdate. Lorsque le joueur tourne la manivelle, la plante grandit verticalement. Plus la rotation est rapide, plus la vitesse de croissance est élevée. Une vitesse minimale de croissance est toujours appliquée tant que la manivelle est en mouvement, afin de garantir une progression constante. Si le joueur ne tourne pas la manivelle, la plante restera immobile.

Aussi, le joueur peut déplacer la plante horizontalement à l’aide des flèches directionnelles gauche et droite. Ces déplacements permettent d’éviter les obstacles générés sur le mur et de se positionner stratégiquement pour continuer l’ascension.

Une menace permanente pousse le joueur à avancer : de l’eau monte continuellement depuis le bas de l’écran. Si l’eau atteint la fleur, la partie se termine. Cette mécanique impose un rythme continu et empêche une "immobilité du gameplay".

Tout au long de la partie, des obstacles sont générés progressivement à mesure que la plante monte. Leur disposition et la fréquence d'apparition augmentent la difficulté au fil du temps.

Enfin, des évènements temporaires peuvent survenir durant la partie. Ces évènements modifient temporairement les règles du jeu, par exemple en accélérant la montée de l’eau pendant quelques secondes ou en augmentant la vitesse de croissance de la plante. Ils ajoutent de la variété et obligent le joueur à s’adapter rapidement aux changements de situation.


# Contrôles 

Voici les contrôles de notre jeu : 
- `Manivelle` : Fait grandir la plante plus ou moins vite en fonction de la vitesse de rotation de la manivelle
- `Croix directionnelle` : Pour déplacer la plante à droite ou à gauche
- `Bouton B` : Permet de mettre le jeu en pause
- `Bouton A` : Valider une action dans les menus Démarrer, Pause et Game Over


# Obstacles

Au fur et à mesure de l'ascension, différents obstacles apparaitrons pour empêcher/ralentir la progression de notre plante : 
- des fenêtre de différentes tailles (petites, larges, hautes, ...),
- Des balcons, qui bloque une grande largeur
- Des pots de fleur qui tombe, 
- Des humains équipés de taille haie ou de cisailles, qui bloque l'ascension dans un certain rayon


# Dessin du concept

Voici un petit dessin minimaliste expliquant notre concept. 
<img width="1136" height="608" alt="dessin_concept" src="https://github.com/user-attachments/assets/bba738c7-17be-440c-b90b-db80016d6b00" />


# Idées de concepts non retenues 

- Jeu de rythme avec la manivelle
    - Différents niveaux avec des musiques différentes.
    - Le joueur doit tourner la manivelle et appuyer sur les flèches directionnelles en rythme.

- Jeu de plateforme avec système pour remonter le temps via la manivelle
    - Jeu de plateformes avec différents niveaux
    - Manivelle pour ralentir/remonter dans le temps dans le niveau.

Ces deux idées n'ont pas étés retenus car elles ont un nombre de niveau fini, ce qui pourrais faire arrêter le joueur. Nous avons finalement opté pour le jeux de la plante grimpante pour sa re-jouabilité et sa prise en main rapide.