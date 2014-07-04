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