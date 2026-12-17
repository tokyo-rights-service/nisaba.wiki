# nisaba user guide

nisaba edits local text files and shows structured views of CSV, TSV, Markdown and JSON. Start with [installation and checksum verification](https://github.com/tokyo-rights-service/nisaba/wiki/Installation) for [Windows preview 0.1.0-preview.5](https://github.com/tokyo-rights-service/nisaba/releases/tag/v0.1.0-preview.5).

**Use copies of trusted, non-sensitive files.** The editor can overwrite files. [Recovery](https://github.com/tokyo-rights-service/nisaba/wiki/Recovery) can store unsaved text and paths locally in plain text. The preview uses unsigned installers and manual updates.

## New in preview 5

- **Scroll continuously through [large files](https://github.com/tokyo-rights-service/nisaba/wiki/Large-files#scroll-through-a-large-file).** Scroll or move the cursor toward either end of the current range to reveal more text or CSV and TSV rows. Each split pane and window keeps its own position.
- **Jump to a line with [Ctrl+G](https://github.com/tokyo-rights-service/nisaba/wiki/Large-files#go-to-a-line).** In the main pane of either window, enter a line number anywhere in the text loaded so far.
- **Keep folder names in view.** Scrolling vertically in the [folder sidebar](https://github.com/tokyo-rights-service/nisaba/wiki/Files-and-windows#folders-and-tabs) now preserves its horizontal position.
- **Security fixes.** nisaba now uses a common API for OS-generated connection keys and applies stricter checks to incoming messages when opening files from another instance or exchanging data with [seere](https://github.com/tokyo-rights-service/nisaba/wiki/Using-seere). Existing version 1 connections remain compatible.

## Display language and scrolling

- [Choose your display language](https://github.com/tokyo-rights-service/nisaba/wiki/Settings-and-shortcuts#change-the-display-language). nisaba follows your system language or lets you choose English, Japanese, Simplified Chinese or Korean for all open windows. This guide uses the English labels.
- [Scroll vertically](https://github.com/tokyo-rights-service/nisaba/wiki/Files-and-windows#vertical-scrolling) in the editor, tables, Markdown previews, JSON trees, lists and dialogs. Drag the thumb or click the track at the right edge. In a short window, an outer scrollbar lets you reach both stacked panes.

## Working with files and panes

- [Open a text file as a table](https://github.com/tokyo-rights-service/nisaba/wiki/CSV-and-TSV#detect-tables-in-text-files). nisaba detects CSV and TSV data in `.txt` files and files without an extension.
- [Scroll a pane horizontally](https://github.com/tokyo-rights-service/nisaba/wiki/Files-and-windows#horizontal-scrolling). Drag the bar under long lines, Markdown tables, JSON trees, tab strips or search results. Other panes stay in place.
- [Resize the folder sidebar](https://github.com/tokyo-rights-service/nisaba/wiki/Files-and-windows#folders-and-tabs) by dragging its right edge. The width buttons at the bottom are gone.

## Menus and shortcuts

| Menu | Useful shortcuts |
| --- | --- |
| File | **Ctrl+O** opens a file. **Ctrl+S** saves. **Ctrl+Shift+S** saves under a new name. |
| Edit | **Ctrl+Z** undoes an edit. **Ctrl+Shift+Z** redoes it. |
| Search | **Ctrl+F** finds. **Ctrl+H** replaces. **Ctrl+Shift+F** searches a folder. |
| View | **Ctrl+B** shows the folder pane. **Ctrl+Shift+B** toggles the toolbar. |
| Macro | **F6** starts or stops recording. **F7** plays a macro. |
| Window | **Ctrl+Shift+J** splits to the right. **Ctrl+Shift+K** splits below. **Ctrl+Shift+N** opens another window. |

Press **Ctrl+Shift+P** and search by command name in any supported language or enter a command ID. For example, search for `app.preferences` to change settings. **F10** opens the menu bar unless you assigned it to another command. Use the arrow keys, **Enter** and **Escape** to navigate.

## Try a cell edit

Press **Ctrl+N** and paste this CSV into the new note.

```csv
id,item,quantity
00123,"Bread, rye",12
00124,Rolls,24
```

1. Press **Ctrl+Shift+P**, type `view.csv` and press **Enter**. Choose **Split**.
2. Find the row with ID `00123`. The quoted comma in `"Bread, rye"` belongs to the item name. The quantity **12** should be in the third column.
3. Double-click **12**, replace it with **15**, and press **Ctrl+Enter** or choose **Apply**. The original text now reads `00123,"Bread, rye",15`. The leading zeros and quotes are still there.
4. Press **Ctrl+Z** once to restore the original row. To keep a copy, press **Ctrl+Shift+S** and choose a new filename ending in `.csv`.

For more examples, follow the [illustrated guide](https://nisaba.rights.tokyo/guide-en) or use the **Download raw file** button on [bakery.tsv](https://github.com/tokyo-rights-service/nisaba/blob/main/site/examples/bakery.tsv), [recipe.md](https://github.com/tokyo-rights-service/nisaba/blob/main/site/examples/recipe.md) and [bread.json](https://github.com/tokyo-rights-service/nisaba/blob/main/site/examples/bread.json). These are three independent files describing the same bakery.

## Find a task

- [Open files, select an encoding and work across windows](https://github.com/tokyo-rights-service/nisaba/wiki/Files-and-windows)
- [Count bytes, select a rectangle and add cursors](https://github.com/tokyo-rights-service/nisaba/wiki/Text-editing)
- [Edit CSV and TSV cells, headers and uneven rows](https://github.com/tokyo-rights-service/nisaba/wiki/CSV-and-TSV)
- [Preview Markdown, toggle tasks and paste tables](https://github.com/tokyo-rights-service/nisaba/wiki/Markdown)
- [Edit JSON, JSONC, JSONL and NDJSON](https://github.com/tokyo-rights-service/nisaba/wiki/JSON)
- [Find, replace, search folders and run macros](https://github.com/tokyo-rights-service/nisaba/wiki/Search-and-macros)
- [Navigate a large document while it loads](https://github.com/tokyo-rights-service/nisaba/wiki/Large-files)
- [Customize shortcuts and move your settings](https://github.com/tokyo-rights-service/nisaba/wiki/Settings-and-shortcuts)
- [Find unsaved work and understand local recovery](https://github.com/tokyo-rights-service/nisaba/wiki/Recovery)
- [Check compatibility with seere](https://github.com/tokyo-rights-service/nisaba/wiki/Using-seere)
- [Troubleshoot common issues](https://github.com/tokyo-rights-service/nisaba/wiki/FAQ)
- [Build the editor and run tests](https://github.com/tokyo-rights-service/nisaba/wiki/Build-and-test)

[Product site](https://nisaba.rights.tokyo/en) · [Source repository](https://github.com/tokyo-rights-service/nisaba) · [Releases](https://github.com/tokyo-rights-service/nisaba/releases)
