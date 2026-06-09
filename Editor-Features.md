_This page is about the features of the notebook editor, which edits the structure of the cells._

_For features of the editors for the cells themselves, see [[Math Features]] and [[Markdown Features]]._

## Editor Modes

The notebook editor has two modes, command mode and edit mode. In command mode, cells can be selected, added, or deleted. Selecting a cell and pressing <kbd>Enter</kbd> will enter edit mode on that cell. Pressing <kbd>Esc</kbd> will exit back to command mode.

## Cell Structure

Cells can be added by
 * Hovering over a cell and clicking `+Math` or `+Markdown`
 * Using the `Cell` drop-down menu in the menu bar
 * Pressing <kbd>a</kbd> or <kbd>b</kbd> in command mode
 * Pressing <kbd>m</kbd> on an empty cell in command mode

Cells can be removed by
 * Hovering over a cell and clicking the trash can
 * Selecting a cell and pressing <kbd>d</kbd> in command mode

To undo any of these changes, press <kbd>z</kbd> or click `Edit > Undo` in the menu bar.

To redo any of these changes, press <kbd>Ctrl</kbd>+<kbd>y</kbd> or click `Edit > Redo`.

## File Management

Cells are contained in a structure called a document. By default documents are saved to a local database on your computer. Documents can be exported as a shareable file (`.qnb`) or as a printed document such as PDF. All document actions can be found under the `File` drop-down in the menu bar

| Action | Keybind |
| ------ | ------- |
| New    | <kbd>Alt</kbd>+<kbd>n</kbd> |
| Open   | <kbd>Ctrl</kbd>+<kbd>o</kbd> |
| Save   | <kbd>Ctrl</kbd>+<kbd>s</kbd> |
| Save As   | <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>s</kbd> |
| Export   | <kbd>Ctrl</kbd>+<kbd>e</kbd> |
| Print   | <kbd>Ctrl</kbd>+<kbd>p</kbd> |

## Toolbox

The toolbox is a collection of equations that can be copied and pasted into your document. To open the toolbox, click on `Toolbox` under the `Edit` drop-down or press <kbd>Alt</kbd>+<kbd>T</kbd>.

In the toolbox dialog, a list of categories is on the left, ended by a `New Category` button. On the right (which may be empty) are the formulas in that category. By default, the toolbox shows all formulas.

To create a formula, first select the category to put it in. Then click on the `New Formula` button. The toolbox will first prompt you for the formula, then it will prompt you for the name of the formula. Formulas can be put into the `All` category, in which case they will be considered categorized.

There is currently no way to delete categories or formulas.

## Styling

By default, the notebook editor will match your system preferences. However, light mode and dark mode can be toggled under the `Theme` drop-down in the menu bar. When a document is printed, it will be printed in light mode.

Cells can be boxed. To box a cell, select a cell, then `Box Cell` under the `Cell` drop-down.

## Help Menu

The `Help` drop-down menu contains useful links as well as a tutorial. The `What's New` button will show the [CHANGELOG](https://github.com/rfblock/qalculate-nb/blob/master/CHANGELOG.md) as seen on the repository.