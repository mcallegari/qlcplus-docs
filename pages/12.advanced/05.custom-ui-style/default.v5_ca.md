---
títol: 'Estil d'interfície personalitzat'
data: '18:18 10-12-2026'
---

QLC+ us permet utilitzar un fitxer personalitzat per canviar l'aspecte de la interfície gràfica d'usuari (GUI).
Si no es troba aquest fitxer, QLC+ començarà amb l'estil per defecte.

Fitxer d'estil
------------------
El fitxer d'estil de la versió 5.x és diferent del fitxer de la versió 4.x i no és compatible amb ella.
El nom del fitxer està codificat a QLC+ i ha de ser: `qlcplusUiStyle.json`
El fitxer d'estil s'ha de col·locar en un directori específic:

* **Linux**: `$HOME/.qlcplus`
* **Windows**: `C:\Users\{Nom d'usuari}\QLC+`
* **OSX**: `$HOME/Library/Application Support/QLC+`

El fitxer d'estil està dividit en seccions. Cada secció correspon a elements d'interfície que es modificaran durant l'execució de QLC+. Les seccions que no cal modificar es poden ometre.
Exemple d'estructura de fitxer d'estil:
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
Podeu aplicar un estil gràficament a QLC+: menú principal, després a "Configuració de la interfície". Després de desar-lo, el fitxer d'estil es desarà a la carpeta de l'usuari (tal com s'ha descrit anteriorment).
L'aspecte de la interfície gràfica (GUI) de QLC+ només està limitat per la vostra imaginació! Si creeu un estil que val la pena compartir, assegureu-vos de compartir-lo amb altres persones publicant-lo al [fòrum QLC+](https://www.qlcplus.org/forum/viewforum.php?f=5).

Nota: No tots els elements de la interfície es poden modificar mitjançant fulls d'estil, ja que alguns estan codificats al codi C++.

Exemple d'un estil blau fosc per a QLC+
---------------------------

Per demostrar la simplicitat, aquí teniu un exemple d'un estil blau fosc per a QLC+.
Si copieu les línies següents al fitxer `qlcplusUiStyle.json` (col·loqueu-lo a la carpeta adequada tal com s'ha descrit anteriorment), la propera vegada que inicieu QLC+, la interfície del programa canviarà per coincidir amb aquest estil.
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