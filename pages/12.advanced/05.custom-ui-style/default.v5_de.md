---
title: 'Eigener Benutzeroberflächen-Stil'
date: '18:18 10-12-2026'
---

QLC+ ermöglicht die Verwendung einer benutzerdefinierten Datei, um das Erscheinungsbild der grafischen Benutzeroberfläche (GUI) anzupassen.
Wird eine solche Datei nicht gefunden, startet QLC+ mit dem Standard-Design.

Datei für den Benutzeroberflächen-Stil
------------------
Die Stil-Datei in Version 5.x unterscheidet sich von der in Version 4.x und ist nicht mit dieser kompatibel.
Der Dateiname ist in QLC+ fest vorgegeben und muss lauten: `qlcplusUiStyle.json`
Die Stil-Datei muss in einem bestimmten Verzeichnis abgelegt werden:

* **Linux**: `$HOME/.qlcplus`
* **Windows**: `C:\Users\{Benutzername}\QLC+`
* **OSX**: `$HOME/Library/Application Support/QLC+`

Die Stil-Datei ist in Abschnitte unterteilt. Jeder Abschnitt entspricht bestimmten Elementen der Benutzeroberfläche, die bei der Ausführung von QLC+ angepasst werden. Abschnitte, die nicht geändert werden sollen, können einfach weggelassen werden.
Beispiel für die Struktur der Stil-Datei:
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
Sie können den Stil direkt in QLC+ über die grafische Benutzeroberfläche konfigurieren: Gehen Sie dazu im Hauptmenü auf „Einstellungen der Benutzeroberfläche“ (Interface Settings). Nach dem Speichern wird die Stil-Datei im Benutzerverzeichnis (wie oben beschrieben) abgelegt.
Wie genau die grafische Benutzeroberfläche (GUI) von QLC+ aussehen soll, hängt allein von Ihrer Fantasie ab! Wenn Sie einen Stil erstellt haben, der auch für andere interessant sein könnte, teilen Sie ihn gerne mit der Community, indem Sie ihn im [QLC+-Forum](https://www.qlcplus.org/forum/viewforum.php?f=5) veröffentlichen. Bitte beachten Sie: Nicht alle Elemente der Benutzeroberfläche lassen sich mithilfe von Stylesheets anpassen, da einige davon fest im C++-Code vorgegeben sind.

Beispiel für einen dunkelblauen Stil für QLC+
----------------------------

Um zu zeigen, wie einfach dies ist, führen wir ein Beispiel für einen dunkelblauen Stil für QLC+ an.
Wenn Sie die unten stehenden Zeilen in die Datei `qlcplusUiStyle.json` kopieren (und diese – wie oben beschrieben – im entsprechenden Ordner ablegen), wird sich die Benutzeroberfläche von QLC+ beim nächsten Programmstart entsprechend diesem Stil anpassen.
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