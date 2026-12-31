--- 
Título: 'Estilo de interfaz personalizado'
Fecha: '18:18 10-12-2026'
---

QLC+ permite usar un archivo personalizado para cambiar la apariencia de la interfaz gráfica de usuario (GUI).

Si no se encuentra dicho archivo, QLC+ se iniciará con el estilo predeterminado.

Archivo de estilo
------------------
El archivo de estilo en la versión 5.x es diferente del archivo en la versión 4.x y no es compatible con ella.

El nombre del archivo está codificado en QLC+ y debe ser: `qlcplusUiStyle.json`
El archivo de estilo debe ubicarse en un directorio específico:

* **Linux**: `$HOME/.qlcplus`
* **Windows**: `C:\Users\{Nombre de usuario}\QLC+`
* **OSX**: `$HOME/Library/Application Support/QLC+`

El archivo de estilo está dividido en secciones. Cada sección corresponde a elementos de la interfaz que se modificarán al ejecutar QLC+. Las secciones que no necesiten modificarse pueden omitirse.

Ejemplo de estructura de archivo de estilo:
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
Puedes aplicar un estilo gráficamente en QLC+: menú principal, luego "Configuración de interfaz". Tras guardar, el archivo de estilo se guardará en la carpeta del usuario (como se describe anteriormente).

¡La apariencia de la interfaz gráfica de usuario (GUI) de QLC+ solo está limitada por tu imaginación! Si creas un estilo que valga la pena compartir, compártelo con otros publicándolo en el [foro de QLC+](https://www.qlcplus.org/forum/viewforum.php?f=5).

Nota: No todos los elementos de la interfaz se pueden modificar mediante hojas de estilo, ya que algunos están codificados directamente en el código C++.

Ejemplo de un estilo azul oscuro para QLC+
---------------------------

Para demostrar su sencillez, aquí tiene un ejemplo de un estilo azul oscuro para QLC+.

Si copia las siguientes líneas en el archivo `qlcplusUiStyle.json` (coloquelo en la carpeta correspondiente, como se indica anteriormente), la próxima vez que inicie QLC+, la interfaz del programa se adaptará a este estilo.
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