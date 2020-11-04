### Keyboard [REF](https://gist.github.com/mrliptontea/4c793ebdf72ed145bcbf)

Go to `Preferences` → `Key Bindings - Default` to explore all default shortcuts and read instructions for packages you installed to find out about their custom key bindings.

| Shortcut | Description |
| ---------| ----------- |
| <kbd>Ctrl</kbd>+<kbd>M</kbd> | GoTo matching bracket |
| <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>M</kbd> | Expand selection to brackets |
| --- | --- |
| <kbd>Ctrl</kbd>+<kbd>F2</kbd> | toggle bookmark |
| <kbd>F2</kbd> | next bookmark |
| <kbd>Shift</kbd>+<kbd>F2</kbd> | previous bookmark |
| <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>F2</kbd> | clear bookmarks |
| --- | --- |
| <kbd>Ctrl</kbd>+<kbd>K</kbd>+<kbd>V</kbd> | Paste from history |


### Settings

```
{
    "font_face": "JetBrains Mono",
    "font_size": 12,
    "ignored_packages":[ "Vintage" ],
    "save_on_focus_lost": true,
    "translate_tabs_to_spaces": true,
    "word_wrap": false,
    "index_files": true,
    "indent_guide_options": ["draw_active"],
    "trim_trailing_white_space_on_save": true,
    "show_encoding": true,
    "show_line_endings": true,
}
```

### Package Control installation

Follow [THIS](https://packagecontrol.io/installation). Sublime uses env `HTTP_PROXY` if available

### Useful packages

* SideBarEnhancements
* Pretty JSON
* Markdown Table Formatter

### Javascript IDE

* Install `TypeScript`
  * Associate to `.js` files: `Syntax` `->` `Open all with current extension as...` `->` `TypeScript`
* Install `SublimeLinter`, `SublimeLinter-eslint`
  * eslint need to be available globally: `npm install eslint --global`
  * To see current file selector: `Tools > Developer > Show Scope Name`

```
{
    "linters": {
        "eslint": { "selector": "source.js, source.ts" }
    }
}
```

### Markdown Preview

* Installa "Markdown Preview"
* Imposta i Setting di utente

```json
{
    "enabled_parsers": ["markdown"],
    "css": "http://gianmarco.gherardi.me/markdown.css",
    "markdown_extensions": [
        "pymdownx.superfences",
        "markdown.extensions.tables"
    ]
}
```

### Explorer context menu "Open with Sublime Text" per directory

```
Windows Registry Editor Version 5.00

[HKEY_CLASSES_ROOT\Folder\shell\Open with Sublime Text]

[HKEY_CLASSES_ROOT\Folder\shell\Open with Sublime Text\command]
@="C:\\Program Files\\Sublime Text 3\\sublime_text.exe \"%1\""
```

### Reset configurazione

Chiudi ST ed elimina la dir `%AppData%\Sublime Text 3`
