# Playdate — Premier test avec la Crank (Lua)

Ce mini tuto sert de **premier pas** pour comprendre **comment lire l’input de la crank** (la manivelle sur le côté de la console).

---

## 1) Les 3 façons principales de lire la crank

### A) Position absolue (0 à 360°)
Donne l’angle actuel de la crank.

```lua
local pos = playdate.getCrankPosition() -- ex: 0..359.999
```
- change : rotation en degrés depuis la dernière fois (positif = sens horaire, négatif = anti-horaire)
- acceleratedChange : version “accélérée” (style accélération souris) → souvent à éviter au début

### B) Delta de rotation depuis la dernière frame
Donne “combien” la crank à tournée depuis la dernière lecture.
```lua
local change, acceleratedChange = playdate.getCrankChange()
```
- change : rotation en degrés depuis la dernière fois (positif = sens horaire, négatif = anti-horaire)
- acceleratedChange : version “accélérée” (style accélération souris)

### C) Lire en “crans” (ticks) pour faire du step-by-step
> Idéal pour menus (“un cran = une action”).
-> nécessite import `"CoreLibs/crank"`
```lua
import "CoreLibs/crank"

local ticks = playdate.getCrankTicks(12) -- 12 crans par tour
```
- ticks vaut souvent -1, 0, +1 (ou plus si tu tournes vite)
- Très pratique pour changer une option de menu cran par cran.

## 2) Détecter si la crank est rangée (dockée)
```lua
local docked = playdate.isCrankDocked()
```
- true = crank rangée
- false = crank sortie

## 3) Exemple complet : tourner un point autour d’un cercle
Ce code :
- lit la crank (delta + position absolue)
- affiche les valeurs à l’écran
- dessine un point qui tourne autour d’un cercle

import "CoreLibs/graphics"
import "CoreLibs/timer"

local gfx <const> = playdate.graphics
local angle = 0 -- on stocke notre angle en degrés
```lua
function playdate.update()
    gfx.clear()

    if playdate.isCrankDocked() then
        gfx.drawText("Déplie la crank !", 10, 10)
    else
        -- Lire le delta depuis la dernière frame
        local change, acceleratedChange = playdate.getCrankChange()

        -- On accumule uniquement le "change" (pas accéléré)
        angle = (angle + change) % 360

        gfx.drawText(string.format("change: %.2f", change), 10, 10)
        gfx.drawText(string.format("accel:  %.2f", acceleratedChange), 10, 30)
    end

    -- Dessin : un point tourne autour d'un cercle
    local cx, cy, r = 200, 120, 60
    local rad = math.rad(angle)
    local px = cx + math.cos(rad) * r
    local py = cy + math.sin(rad) * r

    gfx.drawCircleAtPoint(cx, cy, r)
    gfx.fillCircleAtPoint(px, py, 4)

    -- Position absolue (debug)
    local absPos = playdate.getCrankPosition()
    gfx.drawText(string.format("abs: %.2f deg", absPos), 10, 220)

    playdate.timer.updateTimers()
end
```

## 4) Pense-bête
- `playdate.update()` = boucle principale
- `playdate.getCrankPosition()` = angle absolu (0..360)
- `playdate.getCrankChange()` = delta depuis dernière frame
- `acceleratedChange = delta` accéléré (pas nécessaire pour débuter)
- `playdate.getCrankTicks(n)` = crans (menus), nécessite CoreLibs/crank
- `playdate.isCrankDocked()` = crank rangée ou non