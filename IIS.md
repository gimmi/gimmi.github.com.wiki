### Disabilitare la cache client HTTP per file statici

```xml
<configuration>
  <system.webServer>
    <staticContent>
      <clientCache cacheControlCustom="no-cache, no-store, must-revalidate" />
    </staticContent>
  </system.webServer>
</configuration>
```

[LINK](http://www.iis.net/configreference/system.webserver/staticcontent/clientcache)

### Windows authentication in IIS Express

Edita il file `%UserProfile%\Documents\IISExpress\config\applicationhost.config`

```xml
<system.webServer>
  ...
  <security>
    ...
    <authentication>
      <anonymousAuthentication enabled="false" userName="" />
      <windowsAuthentication enabled="true" />
    </authentication>
    ...
  </security>
  ...
</system.webServer>
```

[LINK](http://stackoverflow.com/a/4813716/66629)

### Impostare l'authorization in IIS/Web.Config

```xml
<system.webServer>
  ...
  <security>
    ...
    <authorization>
      <clear />
      <add accessType="Allow" roles="DOMAIN\Group"/>
    </authorization>
    ...
  </security>
  ...
</system.webServer>
```

[LINK](http://www.iis.net/configreference/system.webserver/security/authorization)

### Aggiungere mime types

```xml

<configuration>
  ...
  <system.webServer>
    ...
    <staticContent>
      ...
      <mimeMap fileExtension=".woff2" mimeType="application/font-woff2" />
```

### Accesso remoto ad IISExpress

[LINK](http://johan.driessen.se/posts/Accessing-an-IIS-Express-site-from-a-remote-computer)

### IISExpress con Fiddler

Per vedere le chiamate `C# => localhost => IISExpress` utilizzare l'indirizzo 

```
http://localhost.fiddler:1234
```

al posto di 

```
http://localhost:1234
```

[LINK](http://fiddlerbook.com/fiddler/help/hookup.asp#Q-LocalTraffic)