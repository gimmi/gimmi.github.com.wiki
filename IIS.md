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