Markdown cells contains rich text and images. As the name suggests, the text is formatted and structured with markdown.

## Creating Markdown Cells

A markdown cell can be created by
 * Hovering on a cell and clicking `+Markdown`
 * Using the `Cell` menu
 * Pressing <kbd>m</kbd> to an empty math cell in command mode

## Rich Text Features

### Text Formatting

Text can be *italicized*, **bolded**, <u>underlined</u>, and ~~striked~~, or some combination. Text can be formatted by selecting a section and pressing a keyboard shortcut, or typing in markdown.

| Keyboard Shortcut | Markdown | Formatted |
| ----------------- | -------- | --------- |
| <kbd>Ctrl</kbd>+<kbd>i</kbd> | `*italic*` | *italic* |
| <kbd>Ctrl</kbd>+<kbd>b</kbd> | `**bold**` | **bold** |
| <kbd>Ctrl</kbd>+<kbd>u</kbd> | `N/A` | <u>underline</u> |
| <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>s</kbd> | `~~strikethrough~~` | ~~strikethrough~~ |

### Headers

Headers can be added by adding a hash (`#`) at the start of a line. Multiple hashes will increase the header level, up to header level 6. For example,

```
# Header 1
## Header 2
```

Would be rendered as

> # Header 1
> ## Header 2

### Lists

Lists can be ordered or unordered. To create an unordered list, type `*` or `-` at the start of a line. To create an ordered list, type a number followed by a period at the start of a line (for example, `1.` or `12.`).

Lists can be nested. To create a nested list, press <kbd>Tab</kbd> on an empty list item. Alternatively, pressing <kbd>Enter</kbd> will end a list.

### Images

Images can be dragged and dropped or pasted into a markdown cell. Images can be dragged to copy from one cell or section to another.

### Code Segments

Code segments can either be inline or block. An inline code segment can be created by using single backticks (`` ` ``). A block code segment can be created by using triple backticks (```` ``` ````)

For example
````
`inline code`
```
block code
```
````

Will be rendered as

> `inline code`
> ```
> block code
> ```

### Page Break

A page break (horizontal rule) can be added by typing a triple hyphen (`---`). It will render as a horizontal line.

When printed, the horizontal line becomes a page break.

### Hyperlinks

Hyperlinks can be added by selecting a section of text and pasting a URL. This will underline the selected text and transform it into a hyperlink. Note that there is no way to remove the underline on a hyperlink, though other formatting still applies.

## Table of Contents

When headers are used, a table of contents will be created. The table of contents shows the header structure, with higher levels be nested. Clicking on an entry in the table of contents will scroll to that header.