### Creare una classe esposta come COM

```cs
using System.Runtime.InteropServices;

[assembly: ComVisible(false)]
[assembly: Guid("NEW-GUID")]

namespace ComInterop
{
    [ComVisible(true)]
    [Guid("NEW-GUID")]
    [InterfaceTypeAttribute(ComInterfaceType.InterfaceIsDual)]
    public interface IServer
    {
        string Echo(string value);
        string EchoVariantTolerant(object value);
        string Prop { get; set; }
    }
    
    [ComVisible(true)]
    [Guid("NEW-GUID")]
    [ClassInterface(ClassInterfaceType.None)]
    public class Server : IServer
    {
        public string Prop { get; set; }

        public string Echo(string value)
        {
            return value;
        }

        public string EchoVariantTolerant(object value)
        {
            // Per supportare il passaggio di valori da variabili 'Variant'
            // utilizzare parametri di tipo 'object' e comvertirli internamente
            return Convert.ToString(value);
        }
    }
}
```

### Registrare la DLL nel sistema

```
C:\Windows\Microsoft.NET\Framework\v4.0.30319\RegAsm.exe /codebase ComInterop.dll
```

per deregistrare

```
C:\Windows\Microsoft.NET\Framework\v4.0.30319\RegAsm.exe /unregister ComInterop.dll
```

Per vedere le chiavi di registry generate

```
C:\Windows\Microsoft.NET\Framework\v4.0.30319\RegAsm.exe /regfile /codebase ComInterop.dll
```

__Early bound/type library__: per poter vedere la DLL nelle references di VB6/VBA e' necessario generare e registrare la typelib. Per fare questo basta aggiungere l'opzione `/tlb` ai comandi sopra. Se il late bound e' sufficiente non serve la typelibrary.


[LINK](http://stackoverflow.com/a/6049554/66629)

### Visualizzare classi e metodi registrati

`C:\Program Files (x86)\Windows Kits\8.1\bin\x86\oleview.exe`

File => View TypeLib... => Point to a .tlb file

### Testare tramite WSH

Per creare gli oggetti COM da WSH e' necessario registrarli con il `RegAsm.exe` del `Framework64`:

```
C:\Windows\Microsoft.NET\Framework64\v4.0.30319\RegAsm.exe /tlb /codebase ComInterop.dll
```

Crea il file `test.vbs`

```vbs
Dim x ' tutte le variabili in WSH sono di tipo Variant
Set x = CreateObject("ComInterop.Server")
Wscript.Echo x.Echo("ciao")
x.Prop = "xxx"
Wscript.Echo x.Prop
Set x = Nothing

```

esegui il file

```
cscript test.vbs
```

### Registration-Free COM Interop (detta anche SxS, SideBySide)

* [Registration-Free COM Interop](https://msdn.microsoft.com/en-us/library/fh1h056h.aspx)
* [How to: Configure .NET Framework-Based COM Components for Registration-Free Activation](https://msdn.microsoft.com/en-us/library/eew13bza.aspx)
* [Registration-Free Activation of .NET-Based Components: A Walkthrough](https://msdn.microsoft.com/en-us/library/ms973915.aspx)
* [Can I use RegFree Com with an application written in Excel VBA?](http://stackoverflow.com/a/765093)
* [Diagnosing SideBySide failures](http://blogs.msdn.com/b/junfeng/archive/2006/04/14/576314.aspx)

[Exposing the indexer / default property via COM Interop](http://stackoverflow.com/questions/299251)
