### Setup Oracle XE

TODO

### Setup Oracle Developer VM

* Da [QUESTA](http://www.oracle.com/technetwork/community/developer-vm/index.html) pagina scarica "Database App Development VM"
* Configura la rete della VM come "Host-only adapter"

```
ssh oracle@192.168.56.101 # pwd: oracle
sqlplus # usr: SYSTEM pwd: oracle
```

### Setup SQL Developer

Scarica `Windows 32-bit/64-bit`, la versione senza la JDK.

Per cambiare la lingua in inglese appendi al file `ide\bin\ide.conf`:

```
AddVMOption -Duser.language=en
```

Per la connessione alla istanza locale di Oracle XE:

* Usr: SYSTEM
* Pwd: secret
* Hostname: localhost
* Port: 1521
* SID: xe

### Creazione user/schema

```
DROP USER UNIT_TESTS CASCADE;
CREATE USER UNIT_TESTS IDENTIFIED BY secret;
GRANT CREATE SESSION, RESOURCE TO UNIT_TESTS;
```
