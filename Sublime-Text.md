### Settings

```json
{
    "font_face": "JetBrains Mono",
    "ignored_packages":[ "Vintage" ],
    "save_on_focus_lost": true,
    "highlight_line": true,
    "translate_tabs_to_spaces": true,
    "word_wrap": false
}
```

### Pacchetti da installare

* Package Control
* SideBarEnhancements
* Markdown Preview
* HTML-CSS-JS Prettify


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

### Installazione package manager

Segui la [procedura ufficiale](https://packagecontrol.io/installation). Se serve la configurazione del proxy lanciare ST in questo modo:

```
SET HTTP_PROXY=http://127.0.0.1:8099
subl
```
