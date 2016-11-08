### Errore al deploy

`FAIL - Unable to delete [F:\apache-tomcat-7.0.33\webapps\balaji]. The continued presence of this file may cause problems.`

[SOLUZIONE](http://stackoverflow.com/a/14899508/66629)


### Lanciare tomcat da commandline

```
%TOMCAT_HOME%\bin\startup.bat
```

### Attivare la management UI

Edit `%TOMCAT_HOME%\conf\tomcat-users.xml`

```
<?xml version='1.0' encoding='utf-8'?>
<tomcat-users>
  <role rolename="manager-gui" />
  <role rolename="manager-script" />
  <role rolename="manager-jmx" />
  <role rolename="manager-status" />
  <user username="admin" password="admin" roles="manager-gui, manager-script, manager-jmx, manager-status" />
</tomcat-users>
```

### Self signed HTTPS

```
$JAVA_HOME/bin/keytool -genkey -alias tomcatssl -keyalg RSA -storepass secret -keystore $CATALINA_HOME/conf/tomcatssl.jks
nano $CATALINA_HOME/conf/server.xml
	<!-- <Connector port="80" URIEncoding="UTF-8" redirectPort="443" /> -->
	<Connector port="443" 
	           URIEncoding="UTF-8"
	           SSLEnabled="true"
	           scheme="https"
	           secure="true"
	           clientAuth="false"
	           sslProtocol="TLS"
	           keystoreFile="$CATALINA_HOME/conf/tomcatssl.jks"
	           keystorePass="secret" />
```

### Impostare il logging JULI (java.util.logging)

* edit `%TOMCAT_HOME%\conf\logging.properties`
* Imposta i livelli per gli handlers (`FINE` = `DEBUG`)
* Imposta i livelli per i logger (se non specificato il livello di default e' `INFO`)
* Imposta il livello di default con `.level = ALL`

### Uso di SLF4J

```xml
<!-- Logging -->
<dependency>
    <groupId>org.slf4j</groupId>
    <artifactId>slf4j-api</artifactId>
    <version>${slf4j.version}</version>
</dependency>
<dependency>
    <groupId>org.slf4j</groupId>
    <artifactId>slf4j-jdk14</artifactId>
    <version>${slf4j.version}</version>
</dependency>
```

Logging di prova

```java
org.slf4j.Logger log = LoggerFactory.getLogger(LoggingConfigurationServletContextListener.class);
log.info("Logging taken from {}", System.getProperty("java.util.logging.config.file"));
log.info("isDebugEnabled: {}", log.isDebugEnabled());
log.debug("SLF4J debug => JUL FINE");
log.info("SLF4J info => JUL INFO");
log.warn("SLF4J warn => JUL WARNING");
log.error("SLF4J error => JUL SEVERE");
```

### Installazione in Linux con systemd (debian 7+)

```
[Unit]
Description=Apache Tomcat

[Service]
Type=simple
User=tomcat
ExecStart=/opt/jdk/bin/java \
-Djava.util.logging.config.file=/opt/tomcat/conf/logging.properties \
-Djava.util.logging.manager=org.apache.juli.ClassLoaderLogManager \
-Djava.endorsed.dirs=/opt/tomcat/endorsed \
-Djava.io.tmpdir=/opt/tomcat/temp \
-Djava.security.egd=file:/dev/urandom \
-Dcatalina.base=/opt/tomcat \
-Dcatalina.home=/opt/tomcat \
-classpath /opt/tomcat/bin/bootstrap.jar:/opt/tomcat/bin/tomcat-juli.jar \
org.apache.catalina.startup.Bootstrap start

[Install]
WantedBy=multi-user.target
```

[LINK](http://homepage.ntlworld.com/jonathan.deboynepollard/FGA/systemd-house-of-horror/tomcat.html)