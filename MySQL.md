### Installazione manuale in Windows

* Scarica http://dev.mysql.com/get/Downloads/MySQL-5.7/mysql-5.7.17-winx64.zip
* Crea il file `my.ini`

```
copy "%MYSQL_HOME%\my-default.ini" "%MYSQL_HOME%\my.ini"
```

* Inizializza i dati e crea l'utente `root` con password vuota

```
"%MYSQL_HOME%\bin\mysqld" --initialize-insecure --log_syslog=0
```

* Crea il file `mysql.cmd`

```
SET MYSQL_HOME=C:\Users\gimmi\Tools\mysql-5.7
start "MySQL Server" %MYSQL_HOME%\bin\mysqld --defaults-file=%MYSQL_HOME%\my.ini --bind-address=127.0.0.1 --console --log_syslog=0 --explicit_defaults_for_timestamp
```

### Installazione di MySQL Workbench
* scarica https://dev.mysql.com/get/Downloads/MySQLGUITools/mysql-workbench-community-6.3.8-winx64-noinstall.zip
  * Verificare l'installazione dei prerequisiti nel file `_README_FOR_ZIP_PACKAGE.txt`

[LINK](http://mysqlbugs.blogspot.it/2014/08/basic-windows-mysql-installation.html)

### Case senitivity per gli identificatori

[LINK](http://dev.mysql.com/doc/refman/5.0/en/identifier-case-sensitivity.html)

### Estrarre dipendenze dalle tabelle

```sql
drop table if exists DEPS;

create table DEPS(
	name varchar(300), 
    DEP_PATH varchar(1000), 
    LVL int
);

insert into DEPS(name, DEP_PATH, LVL)
values('ROOT_TABLE', '', 0);

-- Da eseguire piu volte
insert into DEPS(name, LVL, DEP_PATH)
select
  kcu.TABLE_NAME,
  d.LVL + 1,
  CONCAT(' -> ', kcu.TABLE_NAME, '.', kcu.COLUMN_NAME, ' -> ', kcu.REFERENCED_TABLE_NAME, '.', kcu.REFERENCED_COLUMN_NAME, d.DEP_PATH)
from INFORMATION_SCHEMA.KEY_COLUMN_USAGE kcu
-- inner join INFORMATION_SCHEMA.tables t on(kcu.table_schema = t.table_schema and kcu.table_name = t.table_name and t.table_rows > 0)
inner join DEPS d on(kcu.referenced_table_name = d.name)
where 1=1
and kcu.table_schema = 'my_db'
and kcu.table_name not in(select name from DEPS)
;

select distinct * from DEPS order by lvl;
```