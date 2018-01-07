### Settings

```
{
    "ignored_packages":[ "Vintage" ],
    "save_on_focus_lost": true,
    "highlight_line": true,
    "translate_tabs_to_spaces": true
}
```

### Pacchetti da installare

* Package Control
* SideBarEnhancements
* Markdown Preview
* HTML-CSS-JS Prettify


### Markdown Preview

* Installa "Markdown Preview"
* Crea il file `C:\Users\gimmi\markdown.css`

```
body {
    font-family: sans-serif;
    padding: 45px;
}

code {
    font-family: monospace;
}

pre {
    padding: .5em;
    background-color: #f7f7f7;
}

blockquote {
    margin: 0;
    border-left: .3em solid lightgray;
    padding-left: 1em;
}
```

* Imposta i Setting di utente

```
{
    "enabled_parsers": ["markdown"],
    "css": "C:/Users/gimmi/markdown.css"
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
