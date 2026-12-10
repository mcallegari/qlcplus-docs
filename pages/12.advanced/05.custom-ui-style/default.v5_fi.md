---
Otsikko: 'Mukautettu käyttöliittymätyyli'
Päivämäärä: '18:18 10-12-2026'
---

QLC+:n avulla voit käyttää mukautettua tiedostoa graafisen käyttöliittymän (GUI) ulkoasun muuttamiseen.

Jos tällaista tiedostoa ei löydy, QLC+ käynnistyy oletustyylillä.

Tyylitiedosto
-------------------
Version 5.x tyylitiedosto eroaa version 4.x tiedostosta, eikä se ole yhteensopiva sen kanssa.
Tiedostonimi on kiinteästi koodattu QLC+:aan ja sen on oltava: `qlcplusUiStyle.json`
Tyylitiedosto on sijoitettava tiettyyn hakemistoon:

* **Linux**: `$HOME/.qlcplus`
* **Windows**: `C:\Users\{Käyttäjänimi}\QLC+`
* **OSX**: `$HOME/Library/Application Support/QLC+`

Tyylitiedosto on jaettu osiin. Jokainen osio vastaa käyttöliittymäelementtejä, joita muokataan QLC+:n suorittamisen aikana. Osiot, joita ei tarvitse muokata, voidaan jättää pois.

Esimerkki tyylitiedoston rakenteesta:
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
Voit käyttää tyyliä graafisesti QLC+:n päävalikossa ja sitten 'Käyttöliittymän asetukset' -kohdassa. Tallentamisen jälkeen tyylitiedosto tallennetaan käyttäjäkansioon (kuten yllä on kuvattu).

QLC+:n graafisen käyttöliittymän (GUI) ulkonäköä rajoittaa vain mielikuvituksesi! Jos luot jakamisen arvoisen tyylin, muista jakaa se muiden kanssa julkaisemalla se [QLC+-foorumilla](https://www.qlcplus.org/forum/viewforum.php?f=5).

Huomaa: Kaikkia käyttöliittymäelementtejä ei voi muokata tyylitiedostojen avulla, koska jotkut niistä on kiinteästi koodattu C++-koodiin.

Esimerkki tummansinisestä tyylistä QLC+:lle
---------------------------

Tässä on esimerkki tummansinisestä tyylistä QLC+:lle havainnollistaaksemme sen yksinkertaisuutta.
Jos kopioit alla olevat rivit `qlcplusUiStyle.json`-tiedostoon (sijoita se sopivaan kansioon yllä kuvatulla tavalla), kun seuraavan kerran käynnistät QLC+:n, ohjelman käyttöliittymä muuttuu vastaamaan tätä tyyliä.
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