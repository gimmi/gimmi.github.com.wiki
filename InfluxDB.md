### Development setup

* Unzip in `C:\Users\gimmi\Tools\influxdb`
* Create file `C:\Users\gimmi\Tools\run-influxdb.cmd`

```
SET INFLUXDB_HOME=%~dp0influxdb
SET INFLUXDB_REPORTING_DISABLED=true
SET INFLUXDB_META_DIR=%INFLUXDB_HOME%\meta
SET INFLUXDB_DATA_DIR=%INFLUXDB_HOME%\data
SET INFLUXDB_DATA_WAL_DIR=%INFLUXDB_HOME%\wal
start /MAX /D %INFLUXDB_HOME% influxd.exe
```