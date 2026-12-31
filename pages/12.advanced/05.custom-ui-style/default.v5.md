---
title: 'Custom Interface Style'
date: '18:18 10-12-2026'
---

QLC+ allows you to use a custom file to modify the appearance of its graphical user interface (GUI).
If no such file is found, QLC+ will launch using its default styling.

Style Definition File
------------------
The style definition file for version 5.x differs from the one used in version 4.x and is not compatible with it.
The filename is fixed in QLC+ and must be: `qlcplusUiStyle.json`
This file must be placed in a specific directory:

* **Linux**: `$HOME/.qlcplus`
* **Windows**: `C:\Users\{Username}\QLC+`
* **OSX**: `$HOME/Library/Application Support/QLC+`

The style file is divided into sections. Each section corresponds to specific interface elements that will be modified when QLC+ is running. Sections that do not require changes can be omitted.
Example of the style file structure:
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
You can configure the style graphically within QLC+ by going to the main menu and selecting 'Interface Settings'. Once saved, the style file will be stored in your user directory (as described above).
The final look of the QLC+ graphical user interface (GUI) is limited only by your imagination! If you create a style worth sharing, be sure to let others know about it by posting it on the [QLC+ forum](https://www.qlcplus.org/forum/viewforum.php?f=5).

Please note: not all interface elements can be modified using stylesheets, as some are hardcoded in C++.

Example of a dark blue style for QLC+
----------------------------

To show just how simple this is, here is an example of a dark blue style for QLC+.
If you copy the lines below into a file named `qlcplusUiStyle.json` (placing it in the appropriate folder, as described above), the QLC+ interface will update to reflect this style the next time you launch the program. 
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