Dans ce tuto, nous allons expliquer les différents types de collisions pour un jeu en Lua. 

Ce tuto sera basé sur la vidéo de `squidgod` sur les collisions : https://www.youtube.com/watch?v=27vCPiwgWzQ . De plus, nous allons l'adapter pour aller dans la continuité des tutos précédents, et allons donc utiliser la base du vaisseau spatial présenté dans le tuto [ci-dessous](https://github.com/miel-uqac/playDateExp/wiki/7.-Dessiner-un-sprite-et-lui-ajouter-des-inputs). 

--- 

# Différents types de collisions

### Ajouter une hitbox 

le code `mySprite.setCollideRect(x, y, width, height)` permet d'ajouter une hitbox à un sprite. Cependant, des paramètres peuvent varier : 
- `x` et `y` définissent le point de début de la hitbox, dont le point (0,0) se trouvera en haut à gauche du sprite. Si vous voulez vous approcher du centre de votre sprite, vous pouvez mettre un nombre plus grand (comme dans l'exemple ci dessous)

<img width="457" height="300" alt="image" src="https://github.com/user-attachments/assets/4193fd39-2628-49cf-8fca-78445f4a8de3" />
<img width="457" height="300" alt="image" src="https://github.com/user-attachments/assets/74a8ce82-ae0b-4c74-8e16-2469ad2144a3" />

- `wight` et `height` sont, respectivement, la largeur et la hauteur de la hitbox (en pixel). La taille exacte du sprite peut être obtenue rapidement via la fonction `mySprite:getSize()`. Cette fonction peut être ajoutée directement dans le code d'initialisation de la hit box comme ceci : `mySprite.setCollideRect(x, y, mySprite:getSize())`. Aussi, comme pour `x` et `y` nous pouvons amodifier facilement la hitbox d'un sprite : 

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

Comme mentionné précédemment, il existe 4 types de réactions possibles lorsqu'une collision survient. Pour définir comment votre sprite doit réagir, on utilise la fonction `mySprite:collisionResponse(other)`. Voici les comportements que vous pouvez retourner :
- `Freeze` : Le sprite s'arrête net dès qu'il entre en contact avec l'obstacle. C'est idéal pour un projectile qui doit s'arrêter dans un mur ou un objet lourd qui ne doit plus bouger.
- `Slide` : C'est le mode le plus utilisé pour les personnages. Si vous avancez vers un mur en diagonale, votre sprite va "glisser" le long de celui-ci au lieu de rester bloqué. C'est ce qui rend les déplacements fluides.
- `Bounce` : Le sprite rebondit sur la surface touchée, comme une balle de Pong. Le SDK calcule automatiquement l'angle de rebond pour vous !
- `Overlap` : La collision est détectée (elle apparaît dans le tableau collisions), mais le mouvement n'est pas stoppé. Le sprite passe à travers l'objet. C'est parfait pour des pièces, des boosters ou des zones de déclenchement (triggers).


### Limites des hitbox sur le playdate

Le système de collision de la Playdate est super rapide, mais il a une règle d'or : les hitbox sont des rectangles alignés sur les axes (AABB).

Cela signifie que même si vous faites pivoter votre vaisseau avec setRotation, sa hitbox, elle, ne tournera pas ! Elle restera toujours un rectangle bien droit. Gardez cela en tête pour le design de vos sprites : si votre objet est très long et tourne sur lui-même, la hitbox risque de paraître un peu imprécise.


# Et en pratique ?

Dans votre fichier de classe (par exemple pour fichier `vaisseau`), voici comment mettre en place une réaction de type "Slide" :

```lua
function Ship:collisionResponse(other)
    return "slide"
end
```

Et pour appliquer le mouvement dans votre boucle d'update :
```lua
function Ship:update()
    -- On calcule la destination voulue selon les inputs
    local goalX = self.x + dx
    local goalY = self.y + dy
    
    -- On déplace avec collisions et on récupère la position finale
    local actualX, actualY, collisions, length = self:moveWithCollisions(goalX, goalY)
    
    -- On met à jour la position du sprite avec les valeurs réelles renvoyées
    self:moveTo(actualX, actualY)
end
```

# Optimiser avec les Groupes de Collisions

Si vous avez beaucoup d'objets à l'écran, la Playdate peut ramer car elle essaie de vérifier si chaque objet en touche un autre. Pour éviter cela, on utilise des groupes de collisions.

Il y a 32 groupes (de 1 à 32). Vous pouvez dire : "Mon vaisseau est dans le groupe 1, et il ne doit entrer en collision qu'avec le groupe 2 (les murs)".

Par exemple : 
```lua 
-- Dans l'init du vaisseau
self:setGroups(1) -- Le vaisseau appartient au groupe 1
self:setCollidesWithGroups(2) -- Il ne vérifie les collisions qu'avec le groupe 2
```

---

# Ajouter une hitbox à un obstacle dans notre exemple

Comme expliqué précedement, je vais réutiliser [l'exemple du vaisseau](https://github.com/miel-uqac/playDateExp/wiki/7.-Dessiner-un-sprite-et-lui-ajouter-des-inputs) présenté dans un tutoriel précédent. 


