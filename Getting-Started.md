# Objectifs

Cette section a pour objectif de permettre de lancer un premier projet Playdate fonctionnel, affichant un simple "Hello World" dans le Playdate Simulator.  
Ici, on suppose que le SDK Playdate est déjà installé (voir la page SDK Playdate du wiki).

---

# Installation de Visual Studio Code

Dans un premier temps, il est nécessaire d’installer `Visual Studio Code`, qui servira d’éditeur de code et d’environnement de développement.
Dans la suite du Wiki, Visual Studio Code sera abrégé en `VSCode`.

Vous pouvez télécharger VSCode depuis ce lien : *https://code.visualstudio.com/*

Une fois le téléchargement terminé, lancer l’installateur et finaliser l’installation avec les options par défaut.


# Installation des extensions sur VSCode

Une fois VSCode installé et ouvert, vous devrez ajouter deux extensions indispensables au développement sur Playdate.
Pour cela, allez dans l'onglet `Extensions` de VSCode (dans la barre latérale), et installez :

- `Playdate Debug`, qui permet de compiler et lancer le projet directement dans le Playdate Simulator.
- `Lua`, qui fournit la coloration syntaxique et l’assistance pour le langage Lua.

Une fois ces extensions installées, vous avez tout installé pour coder sur Playdate !


# Récupération du template Playdate

Afin de gagner du temps sur la configuration du projet, nous allons utiliser une base de code existante, disponible sur Github.
Vous pouvez la télécharger ou la cloner depuis le dépôt GitHub suivant : `https://github.com/SquidGodDev/playdate-template`
Ce dépôt fournit une structure de projet Playdate prête à l’emploi, mais une petite adaptation est nécessaire pour coder des jeux sur PlayDate.

Ainsi, après avoir récupéré le template, plusieurs fichiers doivent être nettoyés afin de repartir sur une base minimale :
- Supprimez le contenu du dossier `builds/`
- Supprimez le fichier `README` (ou adaptez le pour expliquer votre projet)
- Vider entièrement le fichier `main.lua`
- Supprimez le fichier `Source/pdxinfo` 

Une fois que c'est fait, nous allons maintenant configurer notre projet et effectuer un premier test.


# Configuration de Visual Studio Code

Pour permettre la compilation et le lancement automatique du projet dans le Playdate Simulator, deux fichiers doivent être modifiés :

- `.vscode/tasks.json`
- `.vscode/launch.json`

Remplacer le contenu actuel par le suivant : 

```json
{
  // Dans tasks.json
  "version": "2.0.0",
  "tasks": [
    {
      "type": "pdc",
      "problemMatcher": ["$pdc-lua", "$pdc-external"],
      "label": "Playdate: Build"
    },
    {
      "type": "playdate-simulator",
      "problemMatcher": ["$pdc-external"],
      "label": "Playdate: Run"
    },
    {
      "label": "Playdate: Build and Run",
      "dependsOn": ["Playdate: Build", "Playdate: Run"],
      "dependsOrder": "sequence",
      "problemMatcher": [],
      "group": {
        "kind": "build",
        "isDefault": true
      }
    }
  ]
}
```

```json
{
  // Dans launch.json
  "version": "0.2.0",
  "configurations": [
    {
      "type": "playdate",
      "request": "launch",
      "name": "Playdate: Debug",
      "preLaunchTask": "${defaultBuildTask}"
    }
  ]
}
```

Une fois cela fait, votre projet est enfin configuré ! Vous pouvez dès maintenant commencer à coder !


# Création du Hello World 

Nous allons maintenant commencer à coder un affichage de "Hello World" sur le Playdate Simulator (ce qui était le but initiale de ce Getting Started).
Pour cela, allez dans votre fichier `source/main.lua`, et copiez le code ci-dessous : 
```lua
-- Importation la bibliothèque graphique
import "CoreLibs/graphics"

-- Raccourci pour playdate.graphics (moins de texte à écrire)
local gfx = playdate.graphics

-- Fonction d'initialisation (n'est appelée que au lancement)
function init()
    gfx.clear() -- Fonction utilisée pour effacer le contenu de l'écran
end

init()

-- Fonction appelée à chaque image (équivalent de Tick() sur Unreal Engine)
function playdate.update()
    gfx.clear()
    gfx.drawText("Hello World !", 100, 100) 
end
``` 

Une fois ce code copié dans votre `main.lua`, appuyez sur "Run and Build" dans la barre verticale de VSCode (ou appuyez sur F5). 
Cela exécutera le code de votre main, et lancera automatiquement le Playdate Simulator avec votre jeu dessus.

Cela devrais ressembler à ceci : 

<img width="266" height="426" alt="image" src="https://github.com/user-attachments/assets/247d8ab1-4e29-44d6-942a-56630bd4af4a" />


## Félicitation !
Bravo, vous avez maintenant une base pour le développement sur Playdate !
Cette base servira de point de départ pour le développement tout au long du projet.



