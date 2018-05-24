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
* Esegio come **Amministratore** il comando:

```
"%JAVA_HOME%\bin\keytool.exe" -importcert -keystore "%JAVA_HOME%\jre\lib\security\cacerts" -storepass changeit -alias "Cloud Services Root CA" -file "Cloud Services Root CA.cer"
```

[LINK](https://docs.microsoft.com/en-us/azure/java-add-certificate-ca-store)

### Eliminare un keystore alias

```
keytool -keystore "%JAVA_HOME%\jre\lib\security\cacerts" -storepass changeit -delete -alias mycert
```