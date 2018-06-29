### Run with elevated privileges (no UAC)

Crea il file `run.reg` ed eseguilo

```
Windows Registry Editor Version 5.00

[HKEY_CURRENT_USER\Software\Microsoft\Windows NT\CurrentVersion\AppCompatFlags\Layers]
"C:\\Program Files (x86)\\Microsoft Visual Studio\\2017\\Professional\\Common7\\IDE\\devenv.exe"="^ RUNASADMIN"
```

### Navigare i sorgenti del .NET Framework

[Configure Visual Studio 2013 for debugging .NET framework](https://referencesource.microsoft.com/setup.html)
[Microsoft Reference Source Browser](https://referencesource.microsoft.com)

Esiste anche l'estensione per VisualStudio [Ref12](https://marketplace.visualstudio.com/items?itemName=SchabseSLaks.Ref12) che permette di mappare il tasto F12 e ridirezionarsi alla pagina web

### Navigare i sorgenti di pacchetti NuGet

Aggiungi https://nuget.smbsrc.net/  in Visual Studio `Tools -> Options -> Debugger -> Symbols`

[Moving to the new SymbolSource engine](https://tripleemcoder.com/2015/10/04/moving-to-the-new-symbolsource-engine)
[Symbol Packages](http://docs.nuget.org/ndocs/create-packages/symbol-packages)

### Keyboard shortcut

* `Ctrl + ,` Navigate To
* `F12` Goto definition
* `Ctrl + .` Open light bulb (when visible)
* `Ctrl + K, Ctrl + C` Comment, `Ctrl + K, Ctrl + U` Uncomment
* `Ctrl + ]` Goto matching brackets, `Ctrl + Shift + ]` Select text in brackets
* `Shift+F12` Find Usages. `F8` / `Shift + F8` move next/previous
* `Ctrl + -` / `Ctrl + Shift + -` Navigate backward/forward
* `Ctrl + I` Incremental search current file, `F3` to find next, `Esc` to cancel
* `Shift + Alt + Enter` Full screen code
* `CTRL + K, CTRL + I` Display quick info

