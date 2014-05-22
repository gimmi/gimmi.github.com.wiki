Install just the "Debugging Tools for Windows" from [Microsoft Windows SDK for Windows 7 and .NET Framework 4](http://www.microsoft.com/en-us/download/details.aspx?id=8279)
[Srcsrv](http://msdn.microsoft.com/en-us/library/windows/hardware/ff558791(v=vs.85).aspx) related tools are located in `C:\Program Files\Debugging Tools for Windows (x64)\srcsrv`

### Visualizzare i file sorgente referenziati in un PDB

````
srctool -r File.pdb
````

### Scrivere lo stream "srcsrv" nel PDB

````
pdbstr.exe -w -s:srcsrv -p:"c:\path\Lib.pdb" -i:"c:\path\Lib.pdb.srcsrv"
````

### Leggere lo stream "srcsrv" dal PDB

`pdbstr.exe -r -s:srcsrv -p:"ADOUtils.pdb"`

### Links

* [GitHubLink](https://github.com/geertvanhorrik/githublink)
