---
Titel: 'Aangepaste interfacestijl'
Datum: '18:18 10-12-2026'
---

Met QLC+ kunt u een aangepast bestand gebruiken om het uiterlijk van de grafische gebruikersinterface (GUI) te wijzigen.

Als een dergelijk bestand niet wordt gevonden, start QLC+ met de standaardstijl.

Stijlbestand
------------------
Het stijlbestand in versie 5.x verschilt van het bestand in versie 4.x en is er niet mee compatibel.

De bestandsnaam is vastgelegd in QLC+ en moet zijn: `qlcplusUiStyle.json`
Het stijlbestand moet in een specifieke map worden geplaatst:

* **Linux**: `$HOME/.qlcplus`
* **Windows**: `C:\Users\{Gebruikersnaam}\QLC+`
* **OSX**: `$HOME/Library/Application Support/QLC+`

Het stijlbestand is onderverdeeld in secties. Elke sectie komt overeen met interface-elementen die tijdens het gebruik van QLC+ worden aangepast. Secties die niet hoeven te worden aangepast, kunnen worden weggelaten.

Voorbeeldstructuur van een stijlbestand:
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
U kunt een stijl grafisch toepassen in QLC+: hoofdmenu, vervolgens 'Interface-instellingen'. Na het opslaan wordt het stijlbestand opgeslagen in de gebruikersmap (zoals hierboven beschreven).

Het uiterlijk van de grafische interface (GUI) van QLC+ wordt alleen beperkt door uw fantasie! Als u een stijl maakt die het delen waard is, deel deze dan met anderen door deze te plaatsen op het [QLC+ forum](https://www.qlcplus.org/forum/viewforum.php?f=5).

Let op: niet alle interface-elementen kunnen worden aangepast met stylesheets, omdat sommige hardgecodeerd zijn in de C++-code.

Voorbeeld van een donkerblauwe stijl voor QLC+
---------------------------

Om te laten zien hoe eenvoudig het is, volgt hier een voorbeeld van een donkerblauwe stijl voor QLC+.

Als u de onderstaande regels kopieert naar het bestand `qlcplusUiStyle.json` (plaats dit in de juiste map zoals hierboven beschreven), zal de interface van QLC+ de volgende keer dat u het programma start, veranderen in deze stijl.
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