### Lanciare tomcat da commandline

```
%TOMCAT_HOME%\bin\startup.bat
```

### Impostare il logging JULI (java.util.logging)

* edit `%TOMCAT_HOME%\conf\logging.properties`
* Imposta i livelli per gli handlers (`FINE` = `DEBUG`)
* Imposta i livelli per i logger (se non specificato il livello di default e' `INFO`)
* Imposta il livello di default con `.level = ALL`