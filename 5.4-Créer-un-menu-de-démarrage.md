# Concept de base

Sur Playdate, le jeu s'exécute en boucle via la fonction `playdate.update()`. Pour afficher un menu puis le jeu, on utilise une Machine à États (State Machine). C'est un simple interrupteur qui dit au code : "Si on est au menu, affiche le titre. Si on est en jeu, exécute le gameplay".

## Définir les états

On utilise des variables constantes pour nommer nos écrans. Cela évite de se tromper en écrivant des chaînes de caractères.

```Lua
local STATE_MENU = 0
local STATE_PLAYING = 1
local gameState = STATE_MENU -- État initial
```

## La structure de l'Update

La fonction update() devient un centre de tri. On utilise une structure if / elseif pour séparer les univers.

```Lua
function playdate.update()
    gfx.clear() -- On nettoie l'écran à chaque frame

    if gameState == STATE_MENU then
        drawMenu()
    elseif gameState == STATE_PLAYING then
        drawGame()
    end
end
```

## Détecter l'entrée du joueur

Pour passer du menu au jeu, on utilise la fonction `playdate.buttonJustPressed()`.

Pourquoi `buttonJustPressed` ? Parce que si on utilise `isButtonPressed`, le jeu détectera l'appui sur plusieurs frames et risque de lancer des actions en jeu instantanément. `JustPressed` ne renvoie "vrai" qu'une seule fois au moment du clic.

```Lua
if playdate.buttonJustPressed(playdate.kButtonA) then
    gameState = STATE_PLAYING
    playdate.resetElapsedTime() -- CRUCIAL
end
```

**ATTENTION !** Sur le temps `(Delta Time) : >`
- **Si** votre jeu utilise `playdate.getElapsedTime()` pour le mouvement, vous devez appeler `playdate.resetElapsedTime()` juste avant de passer en mode jeu. 
- **Sinon**, le jeu va calculer tout le temps passé dans le menu comme du temps de mouvement, et vos objets se "téléporteront" au démarrage.

## Affichage du texte

Le SDK Playdate propose plusieurs fonctions pour le texte. Pour un menu, la plus utile est :
`gfx.drawTextAligned("Texte", x, y, kTextAlignment.center)`

Cela permet de centrer parfaitement vos titres sans calculer les pixels à la main.

Et voila ! Vous avez un menu principal, ainsi qu'une façon de passer de ce menu au gameplay de votre jeu !