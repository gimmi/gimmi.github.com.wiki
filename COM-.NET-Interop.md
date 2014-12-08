### Creare una classe esposta come COM

```cs
using System.Runtime.InteropServices;

[assembly: ComVisible(false)]
[assembly: Guid("135f12cf-825a-486d-8962-336f10ea49e9")]

namespace ComInterop
{
    [ComVisible(true)]
    [Guid("5A7B746F-8426-455C-83D9-CF4CC7B5DB11")]
    public interface IServer
    {
        string Echo(string value);
        string Prop { get; set; }
    }
    
    [ComVisible(true)]
    [Guid("B82F308A-4B93-43E4-9D4C-5E5F04B47BD5")]
    [ClassInterface(ClassInterfaceType.None)]
    public class Server : IServer
    {
        public string Prop { get; set; }
        public string Echo(string value)
        {
            return value;
        }
    }
}
```

### Registrare la DLL nel sistema

```
C:\Windows\Microsoft.NET\Framework\v4.0.30319\RegAsm.exe /tlb /codebase ComInterop.dll
C:\Windows\Microsoft.NET\Framework64\v4.0.30319\RegAsm.exe /tlb /codebase ComInterop.dll
```

Questi comandi aggiungono la chiave di registry `HKEY_CLASSES_ROOT\TypeLib\{ASSEMBLY-GUID}`

[LINK](http://stackoverflow.com/a/6049554/66629)

### Visualizzare classi e metodi registrati

`C:\Program Files (x86)\Windows Kits\8.1\bin\x64\oleview.exe`

File => View TypeLib... => Point to a .tlb file

### Testare tramite WSH

Crea il file `test.vbs`

```vbs
Dim x
Set x = CreateObject("ComInterop.Server")
MsgBox(x.Echo("ciao"))
x.Prop = "xxx"
MsgBox(x.Prop)
Set x = Nothing

```

esegui il file

```
cscript test.vbs
```

