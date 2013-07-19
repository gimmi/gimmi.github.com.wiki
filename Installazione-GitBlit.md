* Scarica e unzippa la Java Server JRE 7u25 in `\\server\c$\java`
* Aggiungi 'C:\java\bin' al PTAH
* Unzippato GitBlit 1.2.1 in `\\server\c$\gitblit`
* Muovi il contenuto della dir 'data' in `\\server\c$\gitblit-data`
* Editato `\\server\c$\gitblit-data\gitblit.properties`

````
server.httpsPort = 443
server.httpsBindInterface = 
web.generateActivityGraph = false
````

* Creazione certificato
  * Editato `\\server\c$\gitblit-data\gitblit.properties`

````
server.storePassword = PWD
server.certificateAlias = gitblitcertalias
````

  * keytool -genkey -alias gitblitcertalias -keyalg RSA -keystore C:\gitblit-data\serverKeyStore.jks -keysize 2048 -storepass PWD
    * What is your first and last name? gitblitcertalias
    * What is the name of your organizational unit? xxx
    * What is the name of your organization? xxx
    * What is the name of your City or Locality? xxx
    * What is the name of your State or Province? MO
    * What is the two-letter country code for this unit? IT
    * Usa la stessa password del keystore
  * keytool -certreq -alias gitblitcertalias -keystore C:\gitblit-data\serverKeyStore.jks -file C:\gitblitcertalias.csr -storepass PWD
  * Manda il file 'C:\gitblitcertalias.csr' e chiedi la creazione del certificato
  * keytool -import -trustcacerts -alias rootcert -file C:\rootcert.cer -keystore C:\gitblit-data\serverKeyStore.jks -storepass PWD
  * keytool -import -trustcacerts -alias internalcert -file C:\internalcert.cer -keystore C:\gitblit-data\serverKeyStore.jks -storepass PWD
  * keytool -import -alias gitblitcertalias -file C:\certnew.cer -keystore C:\gitblit-data\serverKeyStore.jks -storepass PWD
* Eseguito 'java -jar gitblit.jar --baseFolder C:\gitblit-data'
  * Verifica la possibilita di accedere ad https://server come admin/admin
* Installazione come servizio
  * Dai all'utente DOMAIN\User full control sulle cartelle 'C:\gitblit' e 'C:\gitblit-data'
  * edita il file 'C:\gitblit\installSeervice.cmd'
    * Aggiusta la variabile ARCH utilizzando quello che dice 'ECHO %PROCESSOR_ARCHITECTURE%'
  * esegui 'C:\gitblit\installSeervice.cmd'
  * esegui 'C:\gitblit\gitblitw.exe'
    * Nel tab 'Startup' togli il parametro 'storePassword'
    * Nel tab 'Startup' modifica il parametro 'baseFolder' a 'C:\gitblit-data'
    * Nel tab 'Shutdown' modifica il parametro 'baseFolder' a 'C:\gitblit-data'
    * Nel tab 'Java' uncheck 'Use default Java'
    * Seleziona 'C:\Java\jre\bin\server\jvm.dll' come JVM
  * Edita il servizio da 'Services' ed impostalo per essere eseguito con DOMAIN\User
  * Lancia il servizio
  * In caso di problemi, i log stanno in '`\\server\c$\gitblit\logs'`
* LDAP Authentication
  * Editato `\\server\c$\gitblit-data\gitblit.properties`

````
realm.userService = com.gitblit.LdapUserService
realm.ldap.server = ldaps://subdomain.domain.com
realm.ldap.username = DOMAIN\\User
realm.ldap.password = <la password>
realm.ldap.maintainTeams = true
realm.ldap.accountBase = dc=xxx,dc=domain,dc=com
realm.ldap.groupBase = dc=xxx,dc=domain,dc=com
realm.ldap.admins = "@Developer admins"
````

  * Verifica che gli utenti appartenenti a 'Developer admins' abbiano accesso come admin, quindi elimina l'utente 'admin'

### Logging su LogFaces

* Crea il file `\\server\c$\gitblit\log4j.properties`
* Copia `lfsappenders-3.2.3.jar` in `\\server\c$\gitblit\ext`

````
log4j.rootCategory=DEBUG, LFSU

log4j.logger.org.apache.wicket=INFO
log4j.logger.org.apache.wicket.RequestListenerInterface=WARN
log4j.logger.org.apache.wicket.protocol.http.HttpSessionStore=WARN

log4j.appender.LFSU=com.moonlit.logfaces.appenders.LFUDPAppender
log4j.appender.LFSU.remoteHost=logfaces.server.it
log4j.appender.LFSU.port=55201
log4j.appender.LFSU.locationInfo=true
log4j.appender.LFSU.application=GitBlit
````
* Lancia `\\server\c$\gitblit\gitblitw.exe` ed aggiungi a Java => Java Options

`-Dlog4j.configuration=file:///C:/gitblit-data/log4j.properties`
