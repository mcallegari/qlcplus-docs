--- 
título: 'Estilo de Interface Personalizado'
data: '18:18 10-12-2026'
---

O QLC+ permite que você use um arquivo personalizado para alterar a aparência da interface gráfica do usuário (GUI).

Se tal arquivo não for encontrado, o QLC+ iniciará com o estilo padrão.

Arquivo de Estilo
------------------
O arquivo de estilo na versão 5.x é diferente do arquivo na versão 4.x e não é compatível com ela.

O nome do arquivo é fixo no QLC+ e deve ser: `qlcplusUiStyle.json`
O arquivo de estilo deve ser colocado em um diretório específico:

* **Linux**: `$HOME/.qlcplus`
* **Windows**: `C:\Users\{Nome de Usuário}\QLC+`
* **OSX**: `$HOME/Library/Application Support/QLC+`

O arquivo de estilo é dividido em seções. Cada seção corresponde a elementos da interface que serão modificados durante a execução do QLC+. Seções que não precisam ser modificadas podem ser omitidas.

Exemplo de estrutura de arquivo de estilo:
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
Você pode aplicar um estilo graficamente no QLC+: menu principal, depois 'Configurações da Interface'. Após salvar, o arquivo de estilo será salvo na pasta do usuário (como descrito acima).

A aparência da interface gráfica (GUI) do QLC+ é limitada apenas pela sua imaginação! Se você criar um estilo que valha a pena compartilhar, não deixe de compartilhá-lo com outras pessoas, publicando-o no [fórum do QLC+](https://www.qlcplus.org/forum/viewforum.php?f=5).

Observação: Nem todos os elementos da interface podem ser modificados usando folhas de estilo, pois alguns estão codificados diretamente no código C++.

Exemplo de um estilo azul escuro para o QLC+
---------------------------

Para demonstrar como é simples, aqui está um exemplo de um estilo azul escuro para o QLC+.

Se você copiar as linhas abaixo para o arquivo `qlcplusUiStyle.json` (coloque-o na pasta apropriada, conforme descrito acima), na próxima vez que você iniciar o QLC+, a interface do programa mudará para corresponder a esse estilo.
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