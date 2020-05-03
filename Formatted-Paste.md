# Formatted Paste

With <kbd>cmd</kbd>+<kbd>shift</kbd>+<kbd>v</kbd> this extension will attempt to determine what sort of content is in the clipboard, and reformat for LaTeX accordingly.

Currently the following are supported
 - [Unicode characters](#text-replacement) 🡒 LaTeX characters (e.g. `“is this… a test”` 🡒 ` ``is this\ldots a test'' `)
 - Paste [table cells](#tables) (from spreadsheet programs or similar) 🡒 tabular
 - Paste [images](#images), customisable template
 - Paste location of CSVs/images to have them included

## Text Replacement
This is applied to all pasted text. This currently performs a few RegEx replacements — currently it looks for
 - Characters that need to be escaped (e.g. &,%,$,…)
 - Quotes (both “smart” and "dumb")
 - Unicode Symbols (e.g. °,£,—,…)
 - Typographic approximations (e.g. ... to `\ldots`)

## Tables
When the text is split by newlines and tabs into 'cells', if the number of columns is consistent, and both the number of rows and columns are both greater than one: the clipboard content is treated as a table.

Basically we apply text replacement to the 'cells' and then wrap everything up in `\begin{tabular} ... \end{tabular}`
with LaTeX-appropriate table formatting.

This functionality is also triggered if you 'formatted-paste' the path to a `.csv` file.

There are a few settings that you can tweak:
#### latex-utilities.formattedPaste.tableColumnType

| Type | Default Value |
|---|---|
| _string_ | `l` |

#### latex-utilities.formattedPaste.tableBooktabsStyle
Whether or not to use the booktabs `\\toprule`, `\\midrule`, and `\\bottomrule` commands in the table.

| Type | Default Value |
|---|---|
| _bool_ | `true` |

#### latex-utilities.formattedPaste.tableHeaderRows
Number of header rows to assume. Set to **`0`** to disable.

| Type | Default Value |
|---|---|
| _integer_ | `true` |

## Images

VSCode only provides the text content of the clipboard, so for images we have to use platform-specific shell scripts. We try this if the text content of the clipboard is empty.

To determine where the image is saved to, we look in the preamble for the first location listed by `\graphicspath{{folder1/}}`. If we get a result, we save the image to that folder, otherwise we put it in the local folder.

This functionality is also triggered if you 'formatted-paste' the path to a file where the extension is one of:
`.png`, `.jpg`, `.jpeg`, `.eps`, or `.pdf`. In this case, the file is not moved or copied.

Once we know what the file name/path will be, a snippet is generated and inserted at the current cursor position.
This is controlled by one setting.

#### latex-utilities.formattedPaste.image.template
Template for the line(s) to be inseted for the new image.

| Type | Default Value |
|---|---|
| _string_ or _string[]_ | `\\includegraphics{${imageFilePath}}` |

If you use an array of strings they are treated as multiple lines, consistent with VSCode snippets.
This is inserted as a snippet too, so you can also use tabstops such as `$1` etc.
There are also a few templates you can use, seen below.

| Template | Description |
|---|---|
| `${imageFilePath}` | Path to image, relative to current document |
| `${imageFilePathWithoutExt}` | As above, with file extension removed |
| `${imageFileName}` | JThe basename of the file |
| `${imageFileNameWithoutExt}` | Basename without the extension |

##### Example
For the demo in the readme, the following setting is used:
```json
"latex-utilities.formattedPaste.image.template": [
    "\\begin{figure}[!htb]",
    "\t\\centering",
    "\t\\includegraphics[$1]{${imageFilePath}}",
    "\t\\caption{${imageFileNameWithoutExt/[-]/ /}}",
    "\t\\label{fig:${imageFileNameWithoutExt}}",
    "\\end{figure}",
    ""
]
```