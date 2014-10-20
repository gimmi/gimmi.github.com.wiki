### Installazione

* Installa ErLang `otp_win64_17.3.exe` ([Quale?](https://www.rabbitmq.com/which-erlang.html))
* Unzip `rabbitmq-server-windows-3.3.5.zip` in `C:\rabbitmq`
* Installa Rabbit come servizio, configurando la directory dati ([docs](http://www.rabbitmq.com/man/rabbitmq-service.man.html))

```
SET ERLANG_HOME=C:\Program Files\erl6.2
SET RABBITMQ_BASE=C:\rabbitmq-data
MD C:\rabbitmq-data
ECHO "[]." > C:\rabbitmq-data\rabbitmq.config
C:\rabbitmq\sbin\rabbitmq-service.bat install
```
Questi comandi creano la configurazione del servizio nelle seguenti chiavi di registry

```
HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\services\RabbitMQ
HKEY_LOCAL_MACHINE\SOFTWARE\Ericsson\Erlang\ErlSrv\1.1\RabbitMQ
```

### Configurazione

[LINK](http://www.rabbitmq.com/configure.html)

Log, dati e configurazione vengono presi da `%APPDATA%\RabbitMQ\`


### Web Admin

[LINK](http://www.rabbitmq.com/management.html)

```
"C:\Program Files (x86)\RabbitMQ Server\rabbitmq_server-3.3.5\sbin\rabbitmq-plugins.bat" enable rabbitmq_management
sc \\localhost stop rabbitmq
sc \\localhost start rabbitmq
```

[Admin ui on localhost](http://localhost:15672/) (usr: guest, pwd: guest)
