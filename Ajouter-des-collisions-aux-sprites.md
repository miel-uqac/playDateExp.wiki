Dans ce tuto, nous allons expliquer les différents types de collisions pour un jeu en Lua. 

Ce tuto sera basé sur la vidéo de `squidgod` sur les collisions : https://www.youtube.com/watch?v=27vCPiwgWzQ . De plus, nous allons l'adapter pour aller dans la continuité des tutos précédents, et allons donc utiliser la base du vaisseau spatial présenté dans le tuto [ci-dessous](https://github.com/miel-uqac/playDateExp/wiki/7.-Dessiner-un-sprite-et-lui-ajouter-des-inputs). 

--- 

# Différents types de collisions

### Ajouter une hitbox 

le code `mySprite.setCollisionRect(x, y, width, height)` permet d'ajouter une hitbox à un sprite. Cependant, des paramètres peuvent varier : 
- `x` et `y` définissent le point de début de la hitbox, dont le point (0,0) se trouvera en haut à gauche du sprite. Si vous voulez vous approcher du centre de votre sprite, vous pouvez mettre un nombre plus grand (comme dans l'exemple ci dessous)

<img width="457" height="300" alt="image" src="https://github.com/user-attachments/assets/4193fd39-2628-49cf-8fca-78445f4a8de3" />
<img width="457" height="300" alt="image" src="https://github.com/user-attachments/assets/74a8ce82-ae0b-4c74-8e16-2469ad2144a3" />

- `wight` et `height` sont, respectivement, la largeur et la hauteur de la hitbox (en pixel). La taille exacte du sprite peut être obtenue rapidement via la fonction `mySprite:getSize()`. Cette fonction peut être ajoutée directement dans le code d'initialisation de la hit box comme ceci : `mySprite.setCollisionRect(x, y, mySprite:getSize())`. Aussi, comme pour `x` et `y` nous pouvons amodifier facilement la hitbox d'un sprite : 

<img width="1140" height="553" alt="image" src="https://github.com/user-attachments/assets/a6828440-67b9-4b05-b158-b0b4b66ebeb4" />

### Déplacer une hitbox avec un sprite

Basiquement, pour faire bouger un sprite en **Lua**, nous utilisons le code `mySprite:moveTo(x, y)`. Cependant, en utilisant ce code, le sprite bougera sans prendre en compte la hitbox. Pour déplacer votre sprite **ET** que la hitbox soit prise en compte, vous devez utiliser `mySprite:moveWithCollisions(goalX, goalY)`. `goalX` et `goalY` définissent les coordonnées où aimerais que le sprite aie, et gère au cas ou une collision avec une autre hitbox aurais lieu. Cette fonction va renvoyer 4 valeurs : 
- `actualX` et `actualY`, soit la position finale réelle du sprite. Si le sprite a touché un mur, ces coordonnées seront celles du point d'impact (ou de glissement) et non celles du goal initial.
- `collisions` : Un tableau Lua contenant des détails sur chaque collision survenue pendant le mouvement. Chaque élément contient :
    - L'objet touché (`other`).
    - Le type de collision (`freeze`, `slide`, `bounce` ou `overlap`).
    - La normale de collision (pour savoir si on a touché par le haut, le bas, la gauche ou la droite).
- `collisionsLen` : Le nombre de collisions détectées. 

### Les différents types de collisions




