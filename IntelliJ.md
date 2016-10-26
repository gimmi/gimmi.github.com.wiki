### Debug Tomcat con Community edition

Crea il file `tomcat-debug.cmd`

```
SET CATALINA_HOME=%~dp0apache-tomcat-8
SET JPDA_OPTS=-agentlib:jdwp=transport=dt_socket,server=y,suspend=y,address=5005
MKLINK /J "%CATALINA_HOME%\webapps\myapp" "%USERPROFILE%\Sources\myapp\target\myapp"
%~dp0apache-tomcat-8\bin\catalina.bat jpda start
```
