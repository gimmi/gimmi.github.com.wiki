### Debug Tomcat con Community edition

Crea il file `%CATALINA_HOME%\conf\logback.xml`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration scan="true" scanPeriod="10 seconds" debug="true">
	<appender name="FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">
		<file>${CATALINA_HOME}\logs\logback.log</file>
		<rollingPolicy class="ch.qos.logback.core.rolling.FixedWindowRollingPolicy">
			<fileNamePattern>${CATALINA_HOME}\logs\logback.%i.log</fileNamePattern>
			<minIndex>1</minIndex>
			<maxIndex>20</maxIndex>
		</rollingPolicy>
		<triggeringPolicy class="ch.qos.logback.core.rolling.SizeBasedTriggeringPolicy">
			<maxFileSize>10MB</maxFileSize>
		</triggeringPolicy>
		<encoder>
			<charset>UTF-8</charset>
			<pattern>%date [%thread] %-5level %logger - %msg%n</pattern>
		</encoder>
	</appender>

	<logger name="org.flywaydb" level="INFO" />

	<root level="WARN">
		<appender-ref ref="FILE" />
	</root>
</configuration>
```

Crea il file `tomcat-debug.cmd`

```
SET CATALINA_HOME=%~dp0apache-tomcat-8
SET CATALINA_OPTS=-Dlogback.configurationFile=%CATALINA_HOME%\conf\logback.xml
SET JPDA_OPTS=-agentlib:jdwp=transport=dt_socket,server=y,suspend=y,address=5005
MKLINK /J "%CATALINA_HOME%\webapps\myapp" "%USERPROFILE%\Sources\myapp\target\myapp"
%~dp0apache-tomcat-8\bin\catalina.bat jpda start
```
