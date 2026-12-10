---
Titolo: 'Stile dell'interfaccia personalizzato'
Data: '18:18 10-12-2026'
---

QLC+ consente di utilizzare un file personalizzato per modificare l'aspetto dell'interfaccia utente grafica (GUI).

Se tale file non viene trovato, QLC+ si avvierà con lo stile predefinito.

File di stile
------------------
Il file di stile nella versione 5.x è diverso dal file nella versione 4.x e non è compatibile con essa.

Il nome del file è codificato in QLC+ e deve essere: `qlcplusUiStyle.json`
Il file di stile deve essere posizionato in una directory specifica:

* **Linux**: `$HOME/.qlcplus`
* **Windows**: `C:\Users\{Nome utente}\QLC+`
* **OSX**: `$HOME/Library/Application Support/QLC+`

Il file di stile è suddiviso in sezioni. Ogni sezione corrisponde agli elementi dell'interfaccia che verranno modificati durante l'esecuzione di QLC+. Le sezioni che non necessitano di modifiche possono essere omesse.

Esempio di struttura del file di stile:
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
È possibile applicare uno stile graficamente in QLC+: menu principale, quindi "Impostazioni interfaccia". Dopo il salvataggio, il file di stile verrà salvato nella cartella utente (come descritto sopra).
L'aspetto dell'interfaccia grafica (GUI) di QLC+ è limitato solo dalla vostra immaginazione! Se create uno stile che vale la pena condividere, assicuratevi di condividerlo con gli altri pubblicandolo sul [forum di QLC+](https://www.qlcplus.org/forum/viewforum.php?f=5).

Nota bene: non tutti gli elementi dell'interfaccia possono essere modificati tramite fogli di stile, poiché alcuni sono codificati direttamente nel codice C++.

Esempio di stile blu scuro per QLC+
---------------------------

Per dimostrare la semplicità della procedura, ecco un esempio di stile blu scuro per QLC+.
Se si copiano le righe seguenti nel file `qlcplusUiStyle.json` (posizionandolo nella cartella appropriata come descritto in precedenza), al successivo avvio di QLC+ l'interfaccia del programma si adatterà a questo stile.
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