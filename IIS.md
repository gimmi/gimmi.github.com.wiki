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