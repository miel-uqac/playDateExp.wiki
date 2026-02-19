# Playdate - Dessiner un sprite et le faire se déplacer sur l'écran

Dans ce tuto, on va apprendre les instructions lua pour **charger** un sprite, **l'ajouter**, *l'update* et le faire se **déplacer**.

Ce tuto reprend la vidéo de [`Franchovy`](https://www.youtube.com/@franchovy) suivante : https://www.youtube.com/watch?v=RUEGGXtdV-Q

Et il prend pour exemple un **vaisseau spatial**.

---

## 1) Charger l'image du sprite dans le code
```lua
-- abréviations
local gfx <const> = playdate.graphics
local sprite <const> = gfx.sprite

-- créer un nouveau sprite
local spriteImage = gfx.image.new("assets/ship")
local shipSprite =sprite.new(spriteImage)
```
Par soucis de praticité, on créer d'abord des **raccourcis** afin d'écrire moins de fois la même suite d'instruction tel que `playdate.graphics.image.new()` qui devient `gfx.image.new()`.

On va ensuite aller charger notre vaisseau en créant une nouvelle image : `image.new()`.

Puis utiliser cette image pour créer notre sprite : `sprite.new()`.

## 2) Ajouter le sprite
```lua
local function init()
    shipSprite:add()
    shipSprite:moveTo(200, 120)
end
```
- `add()` = mets le sprite dans le jeu

- `moveTo(x,y)` = place le sprite au centre de l’écran (400x240 → centre ~ 200,120)

on fait ces instructions dans le `init()`du code car c'est nortre sprite principal, on va donc l'ajouter qu'une seule fois dans le jeu dans cet exemple.

## 3) Mettre à jour le sprite à l'écran
```lua
function playdate.update()
    sprite.update()
end
```
- `update()` = rafraîchit, dessiner et met à jour tous les sprites à la fois en une instruction.

- On utilise cet instruction dans la boucle `playdate.update()` afin que cette dernière soit exécutée à chaque frames du jeu.

## 4) Déplacer le sprite avec des inputs
Nous allons donner plusieurs possibilités de mouvements à notre sprite: avancer et tourner.

### A) Avancer avec le bouton A
```lua
if playdate.buttonIsPressed(playdate.kButtonA) then
    shipSprite.velocity = 5
else
    shipSprite.velocity = 0
end
```
La vélocité du sprite définis sa vitesse.
- Si A est maintenu : vitesse = 5 (le vaisseau avance)

- Sinon : vitesse = 0 (le vaisseau est arrêté)

### B) Rotations avec la crank
```lua
local crankPosition = playdate.getCrankPosition()
shipSprite:setRotation(crankPosition)
```
Pour lire les inputs de la crank, nous avons un autre [tuto](https://github.com/miel-uqac/playDateExp/wiki/Lire-les-inputs-de-la-crank)

Résultat : le vaisseau pointe toujours dans la direction de la crank.

### C) Déplacer le sprite dans la direction du vaisseau
La crank renvois un angle en *degrés*, mais nous allons utiliser des radians pour les rotations.
```lua
local crankPositionRadians = math.rad(crankPosition)
local vX = shipSprite.velocity * math.cos(crankPositionRadians)
local vY = shipSprite.velocity * math.sin(crankPositionRadians)

shipSprite:moveBy(vX, vY)
```
- `cos(angle)` → combien on avance en X

- `sin(angle)` → combien on avance en Y

- `moveBy(dx, dy)` → bouge le sprite

## 5) Gérer les déplacements hors de l'écran
Dans cet exemple, on est dans un jeu de vaisseau spatial, on voudrais donc que si le vaisseau sort de l'écran, on le téléporte à l'autre bout de celui-ci.
- ** Gauche / Droite**
```lua
if shipSprite.x < -10 then
    shipSprite:moveTo(410, shipSprite.y)
elseif shipSprite.x > 410 then
    shipSprite:moveTo(-10, shipSprite.y)
end
```
- Si x < -10 → on le met à x = 410 (à droite)

- Si x > 410 → on le met à x = -10 (à gauche)

- ** Haut / Bas**
```lua
if shipSprite.y < -10 then
    shipSprite:moveTo(shipSprite.x, 250)
elseif shipSprite.y > 250 then
    shipSprite:moveTo(shipSprite.x, -10)
end
```
- Si y < -10 → on le met à y = 250 (en bas)

- Si y > 250 → on le met à y = -10 (en haut)

---

Et voila, vous connaissez maintenant le code basique pour charger et ajouter un sprite à l'écran ainsi que le déplacer avec des inputs ou des radians.

**Code complet (main.lua) :**
```lua
import "CoreLibs/object"

local gfx <const> = playdate.graphics
local sprite <const> = gfx.sprite

local spriteImage = gfx.image.new("assets/ship")
local shipSprite =sprite.new(spriteImage)

local function init()
    shipSprite:add()
    shipSprite:moveTo(200, 120)

    shipSprite.velocity = 0
end

function playdate.update()
    sprite.update()

    local crankPosition = playdate.getCrankPosition()
    shipSprite:setRotation(crankPosition)

    if playdate.buttonIsPressed(playdate.kButtonA) then
        shipSprite.velocity = 5
    else
        shipSprite.velocity = 0
    end

    local crankPositionRadians = math.rad(crankPosition)
    local vX, vY = shipSprite.velocity * math.cos(crankPositionRadians), shipSprite.velocity * math.sin(crankPositionRadians)

    shipSprite:moveBy(vX, vY)

    if shipSprite.x < -10 then
        shipSprite:moveTo(410, shipSprite.y)
    elseif shipSprite.x > 410 then
        shipSprite:moveTo(-10, shipSprite.y)
    end

    if shipSprite.y < -10 then
        shipSprite:moveTo(shipSprite.x, 250)
    elseif shipSprite.y > 250 then
        shipSprite:moveTo(shipSprite.x, -10)
    end
end

init()
```