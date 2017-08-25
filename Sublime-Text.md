### Settings

```
{
    "ignored_packages":[ "Vintage" ],
    "highlight_line": true,
    "translate_tabs_to_spaces": true
}
```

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