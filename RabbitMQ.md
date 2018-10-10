### Run from Docker

```
docker run --hostname myrabbit --name myrabbit --detach --rm --publish 5672:5672 --publish 15672:15672 rabbitmq:3.7-management
docker logs myrabbit
docker container stop myrabbit
```

### Setup iniziale

* Installa [ErLang](http://erlang.org/download/otp_win64_20.2.exe) ([Quale versione?](https://www.rabbitmq.com/which-erlang.html))
* Download [RabbitMQ Windows binaries](https://dl.bintray.com/rabbitmq/all/rabbitmq-server/3.7.3/rabbitmq-server-windows-3.7.3.zip)
* Unzip `rabbitmq-server-windows-3.7.3.zip` in `C:\rabbitmq\app`
* Configura

```
SET ERLANG_HOME=C:\Program Files\erl9.2
SET RABBITMQ_BASE=C:\rabbitmq\data
MD C:\rabbitmq\data
ECHO []. > C:\rabbitmq\data\rabbitmq.config
C:\rabbitmq\app\sbin\rabbitmq-plugins.bat enable rabbitmq_management
```

### Installazione come servizio Windows

```
C:\rabbitmq\sbin\rabbitmq-service.bat install
C:\rabbitmq\sbin\rabbitmq-service.bat start
```

[docs](http://www.rabbitmq.com/man/rabbitmq-service.man.html)

_Nota_: la configurazione del servizio windows risiede nelle seguenti chiavi di registry

```
HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\services\RabbitMQ
HKEY_LOCAL_MACHINE\SOFTWARE\Ericsson\Erlang\ErlSrv\1.1\RabbitMQ
```

_Nota_: l'interfaccia web di amministrazione e' disponibile all'indirizzo `http://guest:guest@localhost:15672/`

### Esecuzione da console (per sviluppo)

Crea il file `rabbitmq.cmd` con il seguente contenuto

```
SET ERLANG_HOME=C:\Program Files\erl6.2
SET RABBITMQ_BASE=%~dp0rabbitmq-data
start /MAX /D %~dp0 rabbitmq\sbin\rabbitmq-server.bat
```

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

### Shovel

Attivazione

```
C:\rabbitmq\sbin\rabbitmq-plugins.bat enable rabbitmq_shovel
C:\rabbitmq\sbin\rabbitmq-plugins.bat enable rabbitmq_shovel_management
```

Configurazione shovel dinamico

```json
{
    "vhost": "/",
    "component": "shovel",
    "name": "test-shovel",
    "value": {
        "src-uri": "amqp://shovel@",
        "src-queue": "shovel.src-queue",
        "dest-uri": "amqp://shovel:secret@dest-rabbitmq-host",
        "dest-exchange": "dest-exchange",
        "ack-mode": "on-confirm",
        "add-forward-headers": false,
        "delete-after": "never",
        "prefetch-count": 100,
        "reconnect-delay": 60
    }
}
```