### Installazione  di sviluppo in windows

* scarica l'archivio zip
* Unzip in `C:\Users\gimmi\Tools`
* Crea il file `C:\Users\gimmi\Tools\pgsql\run.cmd`

```
@ECHO OFF
IF EXIST "%~dp0data" GOTO INITIALIZED
"%~dp0bin\initdb" --pgdata="%~dp0data" --encoding=UTF8 --no-locale --username=postgres --auth=trust
:INITIALIZED
"%~dp0bin\pg_ctl" -D "%~dp0data" -l "%~dp0log.txt" start
"%~dp0bin\pgAdmin3.exe" --server=localhost:5432
"%~dp0bin\pg_ctl" -D "%~dp0data" stop
```

* Aggiungi i tools postgres al path

```
SET PATH=%PATH%;C:\Users\gimmi\Tools\pgsql\bin
```

Per resettare la configurazione e' sufficiente eliminare la directory `%~dp0\data`. In alternativa a `--no-locale` si puo usare `--locale=us`. I valori di locale disponibili in Windows sono [QUI](http://msdn.microsoft.com/en-us/library/39cwe7zf.aspx)

[LINK](http://www.postgresonline.com/journal/archives/172-Starting-PostgreSQL-in-windows-without-install.html), [LINK](http://www.g-loaded.eu/2011/02/27/locale-windows/)
