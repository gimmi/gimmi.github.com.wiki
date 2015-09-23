### Installazione manuale in Windows

* Scarica `mysql-5.6.26-winx64.zip` da http://dev.mysql.com/
* Crea il file `my.ini`

```
copy "%MYSQL_HOME%\my-default.ini" "%MYSQL_HOME%\my.ini"
```

* Crea il file `mysql.cmd`

```
SET MYSQL_HOME=C:\Users\gimmi\Tools\mysql
start "MySQL Server" %MYSQL_HOME%\bin\mysqld --defaults-file=%MYSQL_HOME%\my.ini --bind-address=127.0.0.1 --console
```

### Installazione di MySQL Workbench
* scarica `mysql-workbench-community-6.3.4-winx64-noinstall.zip`
  * Verificare l'installazione dei prerequisiti nel file `_README_FOR_ZIP_PACKAGE.txt`

[LINK](http://mysqlbugs.blogspot.it/2014/08/basic-windows-mysql-installation.html)

### Case senitivity per gli identificatori

[LINK](http://dev.mysql.com/doc/refman/5.0/en/identifier-case-sensitivity.html)