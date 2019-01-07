### Cleanup

Rimuove tutti i container spenti [REF](https://docs.docker.com/engine/reference/commandline/container_prune/)

```
docker container prune --force
docker container ls --all
```

Rimuove tutte le immagini non utilizzate [REF](https://docs.docker.com/engine/reference/commandline/image_prune/)

```
docker image prune --all --force
docker image ls
```

### Mount host directory

```
docker run --rm --volume=C:/Users/dev/Temp:/data alpine ls -al /data
```

### Some runtime environments

```
docker run --rm microsoft/dotnet:2.1-runtime dotnet --info
docker run --rm python:3.7-alpine3.7 python -VV
```

### Setup Alpine Docker Host

* Download the "virtual" distribution [HERE](https://alpinelinux.org/downloads/)
* Login with user `root` without password
* Run `setup-alpine` to install it
    * When asked, select `sys` mode
* Enable root ssh access by editing `/etc/ssh/sshd_config` and adding `PermitRootLogin yes` [REF](https://askubuntu.com/a/489034)
* Setup Docker by following [THIS](https://wiki.alpinelinux.org/wiki/Docker)
* Comment out the last line in file `/etc/inittab` to avoid log spamming [REF](https://bugs.alpinelinux.org/issues/9324)

### Configure Syslog

```sh
vi /etc/docker/daemon.json
{
    "log-driver": "syslog",
    "log-opts": {
        "tag": "{{.DaemonName}}/{{.ImageName}}/{{.Name}}"
    }
}

service docker restart
docker info --format '{{.LoggingDriver}}'
docker run --rm --name=mycontainer alpine echo "Hello from Docker Container"
tail /var/log/messages
```

See [REF](https://docs.docker.com/config/containers/logging/syslog/), [REF](https://stackoverflow.com/a/37012290/66629)
