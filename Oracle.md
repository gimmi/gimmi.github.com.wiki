### Setup Oracle XE in una VM Windows

* Download [Windows VM image](https://developer.microsoft.com/en-us/microsoft-edge/tools/vms/)
* Download [Oracle XE 32bit](http://www.oracle.com/technetwork/database/database-technologies/express-edition/overview/index.html)
* Install Windows VM on Virtualbox, 
	* Use NAT networking (that is the default)
	* Find Windows VM IP with `ipconfig`
* Setup port forwarding
  * TCP
  * 127.0.0.1:1521
  * <VM IP>:1521
* Disable windows firewall on Windows VM
* Install OracleXE in Windows VM
  * Set SYSTEM password to "secret"
* Install [SQLDeveloper](http://www.oracle.com/technetwork/developer-tools/sql-developer/overview/index-097090.html) on the host
* Connect to OracleXE with the following parameters
  * Username: SYSTEM
  * Password: secret
  * Hostname: 127.0.0.1
  * Port: 1521
  * SID: xe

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
