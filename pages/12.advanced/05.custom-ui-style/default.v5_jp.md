---
タイトル: 'カスタムインターフェーススタイル'
日付: '2026年12月10日 18:18'
---

QLC+では、カスタムファイルを使用してグラフィカルユーザーインターフェース（GUI）の外観を変更できます。

カスタムファイルが見つからない場合、QLC+はデフォルトのスタイルで起動します。

スタイルファイル
------------------
バージョン5.xのスタイルファイルはバージョン4.xのファイルとは異なり、互換性がありません。

ファイル名はQLC+にハードコードされており、`qlcplusUiStyle.json`である必要があります。
スタイルファイルは特定のディレクトリに配置する必要があります。

* **Linux**: `$HOME/.qlcplus`
* **Windows**: `C:\Users\{ユーザー名}\QLC+`
* **OSX**: `$HOME/Library/Application Support/QLC+`

スタイルファイルは複数のセクションに分かれています。各セクションは、QLC+の実行中に変更されるインターフェース要素に対応しています。変更する必要のないセクションは省略できます。

スタイルファイル構造の例：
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
QLC+では、メインメニューから「インターフェース設定」を選択することで、スタイルをグラフィカルに適用できます。保存後、スタイルファイルはユーザーフォルダに保存されます（上記参照）。

QLC+のグラフィカルインターフェース（GUI）の外観は、あなたの想像力次第で無限に広がります！共有する価値のあるスタイルを作成した場合は、[QLC+フォーラム](https://www.qlcplus.org/forum/viewforum.php?f=5)に投稿して、ぜひ他のユーザーと共有してください。

ご注意ください：一部のインターフェース要素はC++コードにハードコーディングされているため、スタイルシートを使用して変更できる要素はすべてではありません。

QLC+のダークブルースタイルの例
---------------------------

QLC+のダークブルースタイルがいかに簡単かを示すために、以下に例を示します。

以下の行を`qlcplusUiStyle.json`ファイルにコピーして（上記の説明に従って適切なフォルダに配置してください）、次回QLC+を起動すると、プログラムのインターフェースがこのスタイルに合わせて変更されます。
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