### Installazione della server JRE

* Scarica `server-jre-7u67-windows-x64.gz`
* Rinomina in .tar.gz
* Unzippa jdk1.7.0_67\jre in C:\jre
* SET JAVA_HOME=C:\jre
* SET PATH=%PATH%;C:\jre\bin

### Aggiungere un certificato HTTPS al keystore di default

* Naviga sul sito https
* Clicca sul lucchetto
* Scarica la catena dei certificati in formato "Base64 encoded X.509 (CER)"
* Importali con il comando:

```
keytool -keystore "%JAVA_HOME%\jre\lib\security\cacerts" -storepass changeit -import -trustcacerts -alias mycert -file C:\temp\mycert.cer
```

[unable to find valid certification path to requested target](http://magicmonster.com/kb/prg/java/ssl/pkix_path_building_failed.html)

### Eliminare un keystore alias

```
keytool -keystore "%JAVA_HOME%\jre\lib\security\cacerts" -storepass changeit -delete -alias mycert
```