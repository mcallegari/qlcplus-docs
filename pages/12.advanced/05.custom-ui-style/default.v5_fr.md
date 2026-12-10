---
title: 'Style d'interface personnalisé'
date: '18:18 10-12-2026'
---

QLC+ permet d'utiliser un fichier personnalisé pour modifier l'apparence de l'interface graphique (GUI).
Si ce fichier est introuvable, QLC+ démarrera avec le style par défaut.

Fichier de style
------------------
Le fichier de style de la version 5.x diffère de celui de la version 4.x et n'est pas compatible avec ce dernier.
Le nom du fichier est imposé par QLC+ et doit être : `qlcplusUiStyle.json`
Ce fichier doit être placé dans un répertoire spécifique :

* **Linux** : `$HOME/.qlcplus`
* **Windows** : `C:\Users\{Nom d'utilisateur}\QLC+`
* **OSX** : `$HOME/Library/Application Support/QLC+`

Le fichier de style est divisé en sections. Chaque section correspond à des éléments de l'interface qui seront modifiés lors de l'exécution de QLC+. Les sections que vous ne souhaitez pas modifier peuvent être omises.
Exemple de structure du fichier de style :
```
{
    "section1": {
        "parameter1": "#color",
        "parameter2": "#color",
        "parameter3": "#color",
    },
    "section2": {
        "parameter1": "#color",
        "parameter2": "#color",
    },
}
```
Vous pouvez configurer le style via l'interface graphique de QLC+ : menu principal, puis «Paramètres de l'interface». Une fois enregistré, le fichier de style sera sauvegardé dans le dossier utilisateur (comme indiqué ci-dessus).
L'apparence finale de l'interface graphique (GUI) de QLC+ ne dépend que de votre imagination ! Si vous créez un style qui mérite d'être partagé, n'hésitez pas à en faire profiter les autres en le publiant sur le [forum QLC+](https://www.qlcplus.org/forum/viewforum.php?f=5). Veuillez noter : tous les éléments de l'interface ne peuvent pas être modifiés via des feuilles de style, car certains sont codés en dur en C++.

Exemple de style bleu foncé pour QLC+
----------------------------

Pour illustrer la simplicité de la démarche, voici un exemple de style bleu foncé pour QLC+.
Si vous copiez les lignes ci-dessous dans un fichier nommé `qlcplusUiStyle.json` (placé dans le dossier approprié, comme indiqué plus haut), l'interface de QLC+ adoptera ce style lors du prochain lancement du logiciel.
```
{
    "colors": {
        "activeDropArea": "#ffff33",
        "bgControl": "#00009a",
        "bgLight": "#42006e",
        "bgLighter": "#00009a",
        "bgMedium": "#00006e",
        "bgStrong": "#330056",
        "bgStronger": "#000056",
        "borderColorDark": "#9999ff",
        "fgLight": "#6666ff",
        "fgMain": "#dbdbdb",
        "fgMedium": "#99ffff",
        "highlight": "#66ffff",
        "highlightPressed": "#6666ff",
        "hover": "#66ff66",
        "sectionHeader": "#006e6e",
        "sectionHeaderDiv": "#3333ff",
        "selection": "#33ffff",
        "toolbarEnd": "#00006e",
        "toolbarHoverEnd": "#5c009a",
        "toolbarHoverStart": "#3333ff",
        "toolbarSelectionMain": "#009a9a",
        "toolbarSelectionSub": "#33ffff",
        "toolbarStartMain": "#5c009a",
        "toolbarStartSub": "#5c009a"
    },
    "sizes": {
        "scalingFactor": 1
    }
}
```