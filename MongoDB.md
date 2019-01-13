## Esecuzione sulla macchina di sviluppo

* Scarica [mongodb-win32-x86_64-2008plus-ssl-latest.zip](http://downloads.mongodb.org/win32/mongodb-win32-x86_64-2008plus-ssl-latest.zip)
* Unzip in `%USERPROFILE%\Tools\mongodb`
* `mkdir %USERPROFILE%\Tools\mongodb\data`
* crea il file `mkdir %USERPROFILE%\Tools\mongodb.cmd`

```
SET MONGODB_HOME=%~dp0mongodb
start "MongoDB" /MAX /D "%MONGODB_HOME%" "%MONGODB_HOME%\bin\mongod.exe" --dbpath data --nojournal
```

## Installazione come servizio Windows

* Scarica `mongodb-win32-x86_64-2008plus-2.6.4.zip`
* Unzip in `C:\mongodb`
* `mkdir d:\data\db`
* `mkdir d:\data\log`
* Crea `c:\mongodb\mongodb.conf`

```
storage:
  dbPath: "d:\\data\\db"
systemLog:
  destination: file
  path: "d:\\data\\log\\mongo.log"
net:
  http:
    enabled: true
```

* Installa il servizio

```
sc.exe create MongoDB binPath= "\"C:\mongodb\bin\mongod.exe\" --service --config=\"C:\mongodb\mongodb.conf\"" DisplayName= "MongoDB" start= "demand"
```

[Manually Create a Windows Service for MongoDB](http://docs.mongodb.org/manual/tutorial/install-mongodb-on-windows/#manually-create-windows-service)

## Visualizzare lo status

[MongoDB status](http://localhost:28017)

## Console

`C:\mongodb\bin\mongo.exe localhost/db`

```js
db.currentOp(); // visualizza le operazioni in esecuzione
db.killOp(opId); // killa l'operazione

// Creazione index

db.collection.getIndexes(); // Indici definiti sulla collection

// background=false index (default) blocks all other operations on a database.
// background=true index construction allows read and write operations to continue while building the index.
db.collection.ensureIndex( { a: 1 }, { name: "inventory", background: false });

// Profiling query
db.setProfilingLevel(2);
db.system.profile.find({ op: 'query', ns: 'logfaces.log' }).limit(1).sort( { ts : -1 } ).pretty();
db.setProfilingLevel(0);
```

### Restore

`mongodump` puo creare backup su singolo file tramite il parametro `--archive`. Gli archivi cosi creati pero possono essere restorati soltanto in DB con lo stesso nome in questo modo:

```
bin\mongorestore.exe --gzip --drop --nsFrom=srcdb.* --nsTo=destdb.* --archive=C:\path\to\db_name.archive
```

Per creare backup piu flessibili su file multipli si puo usare questo comando:

```
bin\mongodump.exe /db:source_db_name /gzip /out:source_db_name_YYYY-MM-DD
```

per il restore:

```
bin\mongorestore.exe /db:destination_db_name /gzip /dir:source_db_name_YYYY-MM-DD/source_db_name
```

### Estrazione di una collection in un file JSON

```
bin\mongoexport.exe --db db_name --collection collection_name --jsonArray --pretty --out file.json
```

[Maggiori Info](https://www.mongodb.com/blog/post/archiving-and-compression-in-mongodb-tools)

### Dump/restore di una singola collection

```
bin\mongodump.exe --port 27017 --db db_name --collection collection_name
bin\mongorestore.exe --port 27017 --db db_name --collection collection_name dump\db_name\collection_name.bson
```