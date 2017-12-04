### Setup Oracle XE in una VM Windows

* Download [Windows VM image](https://developer.microsoft.com/en-us/microsoft-edge/tools/vms/)
* Download [Oracle XE 32bit](http://www.oracle.com/technetwork/database/database-technologies/express-edition/overview/index.html)
* Install Windows VM on Virtualbox, 
	* Use NAT networking (that is the default)
	* Find Windows VM IP with `ipconfig`
* Setup port forwarding
  * TCP
  * 127.0.0.1:1521
  * _guest ip_:1521
* Add inbound rule on Windows firewall
  * Name: OracleXE 1521
  * Protocol: TCP
  * Local port: 1521
  * remote port: *
* Install OracleXE in Windows VM
  * Set SYSTEM password to "secret"
* Install [SQLDeveloper](http://www.oracle.com/technetwork/developer-tools/sql-developer/overview/index-097090.html) on the host
* Connect to OracleXE from SQLDeveloper on host with the following parameters
  * Username: SYSTEM
  * Password: secret
  * Hostname: 127.0.0.1
  * Port: 1521
  * SID: xe

### Oracle developer VM with Oracle 11g

* Scarica l'immagine da [QUI](http://download.oracle.com/otn/other/virtualbox/dd/Oracle_Developer_Day.ova)
* Importa l'immagine in VirtualBox, selezionando "Reinitialize MAC Address"
* Esegui la VM, fai login con usr: **oracle**, pwd: **oracle**
* Setup port forwarding
  * Assicurati che `Network adapter 1` sia impostato in modalita `NAT`
  * Protocol: TCP
  * Host IP: 127.0.0.1
  * Host port: 1521
  * Guest IP: _inserisci l'IP della VM, dovrebbe essere 10.0.2.15_
  * GUEST port: 1521
* Lancia SQLDeveloper nella macchina host, e connettiti con queste credenziali
  * Username: SYSTEM
  * Password: oracle
  * Hostname: localhost
  * Port: 1521
  * SID: orcl
* [Fonte](http://stackoverflow.com/a/23825490/66629)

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

### Disabilitazione expire della password

```
ALTER PROFILE DEFAULT LIMIT PASSWORD_LIFE_TIME UNLIMITED PASSWORD_GRACE_TIME UNLIMITED FAILED_LOGIN_ATTEMPTS UNLIMITED;
ALTER USER SYSTEM IDENTIFIED BY "secret";
```