### Installazione server

* Installa ErLang `otp_win64_17.3.exe` ([Quale?](https://www.rabbitmq.com/which-erlang.html))
* Unzip `rabbitmq-server-windows-3.4.0.zip` in `C:\rabbitmq`
* Installa Rabbit come servizio, configurando la directory dati ([docs](http://www.rabbitmq.com/man/rabbitmq-service.man.html))

```
SET ERLANG_HOME=C:\Program Files\erl6.2
SET RABBITMQ_BASE=C:\rabbitmq-data
MD C:\rabbitmq-data
ECHO []. > C:\rabbitmq-data\rabbitmq.config
C:\rabbitmq\sbin\rabbitmq-service.bat install
C:\rabbitmq\sbin\rabbitmq-plugins.bat enable rabbitmq_management
C:\rabbitmq\sbin\rabbitmq-service.bat start
```
_Nota_: la configurazione del servizio windows risiede nelle seguenti chiavi di registry

```
HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\services\RabbitMQ
HKEY_LOCAL_MACHINE\SOFTWARE\Ericsson\Erlang\ErlSrv\1.1\RabbitMQ
```

_Nota_: l'interfaccia web di amministrazione e' disponibile all'indirizzo `http://guest:guest@localhost:15672/`

### Web Admin

[LINK](http://www.rabbitmq.com/management.html)

```
C:\rabbitmq\sbin\rabbitmq-plugins.bat enable rabbitmq_management
C:\rabbitmq\sbin\rabbitmq-service.bat stop
C:\rabbitmq\sbin\rabbitmq-service.bat start
```

[Admin ui on localhost](http://localhost:15672/) (usr: guest, pwd: guest)

### rabbitmqctl

Per usare il comando e' necessario che l'utente abbia i 'cookie' allineati:

```
copy /Y %WINDIR%\.erlang.cookie %USERPROFILE%
```

Creare un nuovo utente admin che puo accedere da remoto

```
C:\rabbitmq\sbin\rabbitmqctl add_user admin secret
C:\rabbitmq\sbin\rabbitmqctl set_permissions -p / admin ".*" ".*" ".*"
C:\rabbitmq\sbin\rabbitmqctl set_user_tags admin administrator
```
Creare un nuovo utente con permessi R/W sul vhost /

```
C:\rabbitmq\sbin\rabbitmqctl add_user MyUser MyPassword
C:\rabbitmq\sbin\rabbitmqctl set_permissions -p / MyUser "^$" ".*" ".*"
```

### Web API

dump della configurazione in JSON, la documentazione sta [QUI](http://localhost:15672/api/)

```
curl -i -u admin:secret http://localhost:15672/api/definitions
```
***