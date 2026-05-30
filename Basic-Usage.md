# Basic Usage

[Qalculate! Notebook](https://qalc.steg.gy) is a Jupyter-notebook/Google Colab-like environment aimed towards engineers. Unlike most environments, the code ran is typeset math (similar to Desmos).

A tutorial can be accessed in the top menu bar (`Help > Tutorial`).

If at any point you find a bug, have a question, or want a feature, buttons can be found for these under the `Help` menu button.

## Dark Mode
By default, the notebook editor matches your system preferences. To change this, click on `Theme > Toggle Theme`.

## Math Expressions

By default, a math cell should be the only object in the document. Clicking on the cell will make a cursor appear, entering _edit mode_. A list of common functions include
 * <kbd>/</kbd> Create a fraction
 * <kbd>^</kbd> Create an exponent
 * <kbd>s</kbd><kbd>q</kbd><kbd>r</kbd><kbd>t</kbd> Create a square root
 * <kbd>c</kbd><kbd>b</kbd><kbd>r</kbd><kbd>t</kbd> Create a cube root
 * <kbd>n</kbd><kbd>t</kbd><kbd>h</kbd><kbd>r</kbd><kbd>o</kbd><kbd>o</kbd><kbd>t</kbd> Create an n-th order root
 * <kbd>_</kbd> Create a subscript

For a full list of typeset functions, see [[Symbols and Functions]]

Pressing <kbd>Enter</kbd> will run the expression. An output value will appear underneath the cell. Clicking on it will copy the value to your clipboard

## Editor Controls

Whilst in edit mode (typing into a cell), you can press <kbd>Esc</kbd> to exit the cell. This will put you into _command mode_. In command mode, you can edit the structure of the cells instead of their contents.
 * <kbd>&uarr;</kbd> Select the cell above
 * <kbd>&darr;</kbd> Select the cell below
 * <kbd>a</kbd> Insert a math cell <ins>a</ins>bove
 * <kbd>b</kbd> Insert a math cell <ins>b</ins>elow
 * <kbd>d</kbd> Delete a cell
 * <kbd>m</kbd> Convert an empty cell to markdown
 * <kbd>Enter</kbd> Enter edit mode

Additionally, many editor controls can be found under `Cell` in the menu bar.

## Markdown Editors

As stated before, a markdown cell can be created from an empty cell by pressing <kbd>m</kbd> in command mode. Alternatively, a markdown cell can be inserted below a cell by hovering over it and clicking `+ Markdown`.

Unlike math cells, markdown cells cannot be ran. Instead, pressing <kbd>Enter</kbd> will create a new line. Markdown cells are used for text, and cannot (yet) display math. Markdown has special syntax that allows you to format text.

 * `# Header 1` will create a header (of level 1)
 * `## Header 2` will create a smaller header (of level 2)
 * `* Bullet` will create a bulleted list
 * `1. List` will created a numbered list
 * `_italic_` or `*italic*` will create italicized text
 * `__bold__` or `**bold**` will create bolded text

Note that headers and lists must be created at the start of a new line. To exit a list, press <kbd>Enter</kbd> twice. Images can also be pasted into markdown cells.

For a full list of markdown controls, see [[Markdown Features]]

## Toolbox

The toolbox is a collection of user-generated equations. To open the toolbox, click on `Edit > Toolbox` in the menu or press <kbd>Alt</kbd>+<kbd>t</kbd>. By default, the toolbox is empty. You can create either a category or formula with the respective buttons.

When creating a formula, it will first prompt you for the formula. Then, it will prompt you for the name of the formula. You can then access the formula by clicking on it, which will copy it. You can then paste this into your cells with <kbd>Ctrl</kbd>+<kbd>v</kbd>

## Saving and Printing

Your document is automatically saved. You can manually save to manage multiple files, as well as export to `.qnb` or PDF for sharing.

To save the document, press <kbd>Ctrl</kbd>+<kbd>s</kbd> or click on `File > Save` in the menu bar. To save the document under a different name, press <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>s</kbd> or click on `File > Save As`. These actions will save the document to a database stored on your computer.

To export the document as a shareable file, press <kbd>Ctrl</kbd>+<kbd>e</kbd> or click on `File > Export`. Likewise, to import, click on `File > Import`.

To render the document as a PDF, press <kbd>Ctrl</kbd>+<kbd>p</kbd> or click on `File > Print` Note that documents will always be printed in light mode.

## New and Open
To create a new document, press <kbd>Ctrl</kbd>+<kbd>n</kbd> or click on `File > New`.

To open a document, press <kbd>Ctrl</kbd>+<kbd>o</kbd> or click on `File > Open`.