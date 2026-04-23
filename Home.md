# Bienvenue sur le Wiki de Plant Climber !

Bienvenue sur la documentation technique de **Plant Climber**, un jeu *endless runner* développé pour la console Playdate dans le cadre d'un projet universitaire à l'UQAC.

---

# But du jeu

Plant Climber est un jeu où le joueur guide une plante qui grimpe sans fin vers le ciel, en utilisant la **manivelle** de la Playdate. Le but est de survivre le plus longtemps possible en évitant les obstacles, et de battre son meilleur score.

---

# Contenu du Wiki

Ce Wiki est divisé en trois grandes sections :

## Gestion du projet

Ces pages servent à expliquer les contraintes auxquels nous devions faire face lors de notre projet.

| Page | Contenu |
|------|---------|
| [Home](https://github.com/miel-uqac/playDateExp/wiki) | La page de garde de notre Wiki (sur laquelle vous êtes actuellement) |
| [Cahier des charges](https://github.com/miel-uqac/playDateExp/wiki/1.-Cahier-des-charges) | Le cahier des charges |
| [Calendrier](https://github.com/miel-uqac/playDateExp/wiki/2.-Calendrier) | Le calendrier que nous avons tenu pour ce projet |
| [SDK Playdate](https://github.com/miel-uqac/playDateExp/wiki/3.-SDK-PlayDate) | Les explications sur installation et le contenu du SDK |
| [Getting Started](https://github.com/miel-uqac/playDateExp/wiki/4.-Getting-Started) | Des aides pour lancer son premier projet Playdate |


## Tutoriels Playdate

Ces pages sont des guides généraux sur le développement Playdate, réutilisables pour n'importe quel projet.

| Page | Contenu |
|------|---------|
| [Input et manivelle](https://github.com/miel-uqac/playDateExp/wiki/5.1.-Lire-les-inputs-de-la-crank) | Comment gérer les input et les mouvements de la manivelle en Lua pour Playdate |
| [Assets](https://github.com/miel-uqac/playDateExp/wiki/5.2.-Dessiner-importer-un-sprite,-et-lui-ajouter-des-inputs) | Comment créer, importer et utiliser un asset dans un jeu |
| [Collisions](https://github.com/miel-uqac/playDateExp/wiki/5.3.-Ajouter-des-collisions-aux-sprites) | Comment gérer les collisions en Lua ? |
| [Menu principal](https://github.com/miel-uqac/playDateExp/wiki/5.4.-Créer-un-menu-de-démarrage) | Comment créer un menu principal pour votre jeu |
| [La programmation objet en Lua ](https://github.com/miel-uqac/playDateExp/wiki/5.5.-Faire-des-classes-d'objet-en-Lua) | Comment faire de la programmation orientée objet avec un langage qui n'est pas fait pour ?|
| [Persistance des données](https://github.com/miel-uqac/playDateExp/wiki/5.6.-Sauvegarde-et-persistance-des-données) | Pour enregistrer les données du joueur dans votre jeu (high score, skin, ...) |
| [Backgrounds](https://github.com/miel-uqac/playDateExp/wiki/5.7.-Gérer-les-backgrounds) | Comment ajouter un background dans votre jeu, ainsi qu'un système de parallaxe |
| [Sons et bruitages](https://github.com/miel-uqac/playDateExp/wiki/5.8.-Gérer-les-sons-dans-un-jeu-Playdate) | Un tutoriel pour ajouter des musiques ou des bruitages, afin de rendre le jeu plus dynamique |


## Documentation du projet

Ces pages documentent les choix techniques et les implémentations réalisées.

| Page | Contenu |
|------|---------|
| [Concept](https://github.com/miel-uqac/playDateExp/wiki/6.-Concept-de-notre-jeu-Playdate) | Description complète de notre jeu (concept, but, contrôles, ...) |
| [Création du prototype](https://github.com/miel-uqac/playDateExp/wiki/7.-Cr%C3%A9ation-d'un-prototype) | Documentation de la création du permier prototype de notre jeu |
| [Amélioration du prototype](https://github.com/miel-uqac/playDateExp/wiki/8.-Am%C3%A9lioration-de-notre-jeu) | Modifiaction du prototype afin d'avoir un résultat plus beau et jouable |
| [Ressources de notre jeu](https://github.com/miel-uqac/playDateExp/wiki/9.-Ressources-finales-de-notre-jeu) | Une page qui regroupe toutes les ressources utilisées dans notre jeu (assets, musiques, ...) |

---

## Modifier et maintenir le projet

Cette section explique comment s'y retrouver dans le code pour modifier, maintenir ou améliorer le projet.

### Rappel de la structure du projet
```
- assets/
    - audio/                  # Musiques et effets sonores
    - Background/             # Assets du background parallaxe
- main.lua                    # Point d'entrée, boucle de jeu principale
- plant.lua                   # Logique et rendu de la plante
- obstacles.lua               # Classes des obstacles
- bonus.lua                   # Système de bonus collectables
- audio.lua                   # Gestion de l'audio
- ui.lua                      # HUD et menus
- savedata.lua                # Système de sauvegarde des données
- game_constants.lua          # Toutes les constantes du jeu
```

### Modifier une constante de gameplay

Toutes les valeurs de réglage du jeu (vitesses, tailles, intervalles, chemins d'assets...) sont centralisées dans `game_constants.lua`. C'est le premier fichier à consulter si vous voulez ajuster le comportement du jeu sans toucher à la logique :

```lua
-- Exemples de constantes facilement ajustables
SCROLL_SPEED = 28,                       -- vitesse de défilement général
OBSTACLE_SPAWN_INTERVAL_START = 5000,    -- fréquence d'apparition des obstacles
BONUS_SPAWN_INTERVAL = 1000,             -- tous les combien de points un bonus apparaît
SAW_ROTATION_SPEED = 180,                -- vitesse de rotation des scies
```

### Ajouter un nouvel obstacle

1. Ouvrir `obstacles.lua`
2. Créer une nouvelle classe qui hérite de `Obstacle` :
```lua
   MonObstacle = setmetatable({}, {__index = Obstacle})
   MonObstacle.__index = MonObstacle

   function MonObstacle.new(x, y)
       local self = Obstacle.new(x, y, 32, 32)
       -- vos propriétés ici
       return setmetatable(self, MonObstacle)
   end

   function MonObstacle:update(dt, scrollOffset)
       self.y = self.y + scrollOffset
       -- votre logique ici
   end

   function MonObstacle:draw()
       -- votre rendu ici
   end
```
3. Ajouter le spawn dans `updateObstacles` selon le ratio souhaité.
4. Si l'obstacle est circulaire, ajouter un champ `self.radius`.

### Ajouter un nouveau bonus

1. Créer un nouveau fichier (ex: `speed_bonus.lua`)
2. Hériter de `Bonus` :
```lua
   SpeedBonus = setmetatable({}, {__index = Bonus})
   SpeedBonus.__index = SpeedBonus

   function SpeedBonus.new(x, y)
       local self = Bonus.new(x, y)
       return setmetatable(self, SpeedBonus)
   end

   function SpeedBonus:draw(gfx)
       -- votre rendu ici
   end

   function SpeedBonus:onCollect()
       return { type = "mon_effet", ... }
   end
```
3. Importer le fichier dans `main.lua`
4. Gérer le nouvel effet retourné par `onCollect` dans `updateBonuses`

### Ajouter une musique ou un son

1. Placer le fichier audio (`.aiff` ou `.wav`) dans `assets/audio/`
2. Ajouter le chemin dans `game_constants.lua` :
```lua
   SOUND_MON_SON_PATH = "assets/audio/mon_son",
```
3. Dans `audio.lua`, charger et exposer le son :
```lua
   Audio.monSon = playdate.sound.sampleplayer.new(C.SOUND_MON_SON_PATH)

   function Audio.playMonSon()
       if Audio.monSon then Audio.monSon:play() end
   end
```
4. Appeler `Audio.playMonSon()` au bon endroit dans `main.lua`

### Modifier le background

- Pour changer les assets : modifier les chemins dans `game_constants.lua` sous la section `Background parallax`
- Pour changer la vitesse de défilement : modifier `BG_LAYER1_PARALLAX_SPEED`
- Pour ajouter une nouvelle couche : créer un `layer2` avec `createParallaxLayer` dans `main.lua` et appeler `updateAndDrawLayer(layer2, ...)` dans `playdate.update()`

---

# Équipe de projet

| Rôle | Personne |
|------|----------|
| Développement, game design et documentation | **Basile MONOD** (étudiant, UQAC) |
| Développement, game design et documentation | **Edgar MARTIN** (étudiant, UQAC) |
| Supervision | **Damien BRUN** (Professeur, UQAC) |

---
