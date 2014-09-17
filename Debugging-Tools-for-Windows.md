### Installazione

Install just the "Debugging Tools for Windows" from [Microsoft Windows SDK for Windows 7 and .NET Framework 4](http://www.microsoft.com/en-us/download/details.aspx?id=8279)

I tools commandline sono disponibili in questi path:

* `C:\Program Files\Debugging Tools for Windows (x64)`
* `C:\Program Files\Debugging Tools for Windows (x64)\srcsrv`

#### Srcsrv

[Srcsrv](http://msdn.microsoft.com/en-us/library/windows/hardware/ff558791(v=vs.85).aspx) related tools are located in `C:\Program Files\Debugging Tools for Windows (x64)\srcsrv`

### Visualizzare i file sorgente referenziati in un PDB

Visualizza i path ai sorgenti come erano al momento della compilazione

````
srctool -r File.pdb
````

Visualizza il mapping tra path di compilazione e path nel symbol server

````
srctool -x File.pdb
````

### Leggere lo stream "srcsrv" dal PDB

```
pdbstr.exe -r -s:srcsrv -p:"ADOUtils.pdb"
```

### Scrivere lo stream "srcsrv" nel PDB

````
pdbstr.exe -w -s:srcsrv -p:"c:\path\Lib.pdb" -i:"c:\path\Lib.pdb.srcsrv"
````

Lib.pdb.srcsrv

````
SRCSRV: ini ------------------------------------------------
VERSION=2
SRCSRV: variables ------------------------------------------
SRCSRVVERCTRL=https
SRCSRVTRG=https://raw.github.com/gimmi/adoutils/FAKESHA1/%var2%
SRCSRV: source files ---------------------------------------
c:\Users\ggherardi\Sources\adoutils\src\ADOUtils\DisconnectedDataRecord.cs*src/ADOUtils/DisconnectedDataRecord.cs
c:\Users\ggherardi\Sources\adoutils\src\ADOUtils\Command.cs*src/ADOUtils/Command.cs
c:\Users\ggherardi\Sources\adoutils\src\ADOUtils\Connection.cs*src/ADOUtils/Connection.cs
c:\Users\ggherardi\Sources\adoutils\src\ADOUtils\Database.cs*src/ADOUtils/Database.cs
c:\Users\ggherardi\Sources\adoutils\src\ADOUtils\DbFieldConversionUtils.cs*src/ADOUtils/DbFieldConversionUtils.cs
c:\Users\ggherardi\Sources\adoutils\src\ADOUtils\ExtensionMethods.cs*src/ADOUtils/ExtensionMethods.cs
c:\Users\ggherardi\Sources\adoutils\src\ADOUtils\Transaction.cs*src/ADOUtils/Transaction.cs
SRCSRV: end ------------------------------------------------
````

### Dump delle info in un PDB

* Compila `C:\Program Files (x86)\Microsoft Visual Studio 11.0\DIA SDK\Samples\DIA2Dump\dia2dump.sln`

Info: [Dia2dump Sample](http://msdn.microsoft.com/en-us/library/b5ke49f5.aspx). Nota che [Per VS2013 il percorso e' sbagliato](http://connect.microsoft.com/VisualStudio/feedback/details/814147/dia-sdk-installed-into-wrong-directory)

### Visualizzare PATH e GUID del .PDB associato ad un compilato (.EXE o .DLL)

```
C:\Program Files (x86)\Microsoft Visual Studio 12.0\VC\bin\dumpbin.exe /HEADERS File.exe

Debug Directories

    Time Type       Size      RVA  Pointer
-------- ------ -------- -------- --------
54188330 cv           58 003F85A8   3F6DA8    Format: RSDS, {4FB02490-E32E-41FB-B6A5-8A68F8A830BA}, 1, C:\BuildAgent\work\d625d6d842014a3c\File.pdb

```

### Setup symbol server

* Crea la dir `C:\SymSrv`
* Condividi la dir come `\\localhost\SymSrv`
* Assicurati che lo share sia scrivibile dall'utente che esegue la build
* Stora i simboli

```
"C:\Program Files\Debugging Tools for Windows (x64)\symstore.exe" add /r /f "C:\App\*.pdb" /s "\\localhost\SymSrv" /t "Product name"
```

* Crea un nuovo Sito IIS che punta a `C:\SymSrv`
* Crea il file `C:\Temp\SymSrv\web.config`

```
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
    <system.webServer>
        <staticContent>
            <clear />
            <mimeMap fileExtension=".*" mimeType="application/octet-stream" />
        </staticContent>
    </system.webServer>
</configuration>
```

### Verificare (e scaricare) i simboli

You can use the SymChk.exe utility to verify symbols and to build a local symbol cache in a convenient, noninvasive way.

```
"C:\Program Files\Debugging Tools for Windows (x64)\symchk.exe" /r "C:\Temp\App" /s SRV*C:\Temp\SymCache*\\localhost\SymSrv
```

### Verificare il download dei simboli con WinDbg

```
"C:\Program Files\Debugging Tools for Windows (x64)\windbg.exe" "C:\Temp\App\App.exe"
```

* `.cls` cancella la schermata
* `!sym noisy` imposta il log verboso relativo al symbol server
* `.sympath SRV*C:\Temp\SymCache*http://localhost` imposta il symbol server, e la relativa cache locale
* `lm` List Loaded Modules
* `!lmi module` detailed info about a module (including exact symbol info)
* `ld module` loads symbols for the specified module and updates all module information.

### Links

* [Symbol Stores and Symbol Servers](http://msdn.microsoft.com/en-us/library/windows/hardware/ff558840.aspx)
* [PDB Files: What Every Developer Must Know](http://www.wintellect.com/blogs/jrobbins/pdb-files-what-every-developer-must-know)
* [GitHubLink](https://github.com/geertvanhorrik/githublink)
* [There is no usable source information stored to a pdb when building a static 
lib](https://groups.google.com/d/msg/microsoft.public.windbg/WIo0I_f4kHk/QXkkHgKNh7kJ)
* [PROGET FAIL TO INDEX SYMBOL ON A CPP DLL/PDB](http://inedo.com/support/questions/1885)