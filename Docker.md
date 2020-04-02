### Install just the CLI on windows

See [HERE](https://stackoverflow.com/a/60998495/66629)

### Access host from docker container

Use `host.docker.internal`

[REF](https://stackoverflow.com/a/43541732/66629)

### Setup docker registry as proxy

* See [THIS](https://github.com/docker/distribution/issues/3038) bug
* See [THIS](https://docs.docker.com/registry/recipes/mirror/)
* See [THIS](https://stackoverflow.com/questions/29900351/) and [THIS](https://stackoverflow.com/questions/30930847)

Run the registry on `host1`

```
docker volume create registry
docker run -d \
    --name registry \
    --restart unless-stopped \
    -p 5000:5000 \
    -v registry:/var/lib/registry \
    -e HTTPS_PROXY=http://corporate.proxy.if.needed.com:80 \
    -e REGISTRY_PROXY_REMOTEURL=https://my.azurecr.io \
    -e REGISTRY_PROXY_USERNAME=me \
    -e REGISTRY_PROXY_PASSWORD=secret \
     registry:2
```

Configure the insecure registry on the host that need to use the registry:

```
vi /etc/docker/daemon.json
{
  "insecure-registries" : ["host1:5000"]
}
```

To pull the image `my.azurecr.io/foo/bar:latest` use the following command

```
docker pull host1:5000/foo/bar:latest
```

Verify that the image is cached with the following command

```
curl http://localhost:5000/v2/_catalog
```

### Inspect Docker registry

```
curl -u 'username:password' https://myrepo.azurecr.io/v2/_catalog
```

### Installation on Windows 10, without Hyper-V

See [THIS](https://docs.docker.com/install/windows/docker-ee/#use-a-script-to-install-docker-ee) and [THIS](https://www.kauffmann.nl/2019/03/04/how-to-install-docker-on-windows-10-without-hyper-v/)

```
docker run --isolation=process --rm hello-world
```

### Cleanup

```
docker system df --verbose
```

Visualizza informazioni relative allo spazio occupato

```
docker system prune -a --volumes
```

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
### Get log file location

```
docker inspect --format='{{.LogPath}}' $INSTANCE_ID
```

### Copia immagini via file

```
docker image save --output=archive.tar image1 image2
docker image load --input=archive.tar
```

### Mount host directory

```
docker run --rm --volume=C:/Users/dev/Temp:/data alpine ls -al /data
```

### Check if a image is windows or linux

```
docker inspect --format "{{.Os}}" mcr.microsoft.com/dotnet/core/runtime:2.2
```

### Inspect image layers

```
docker run --rm -it `
    -v /var/run/docker.sock:/var/run/docker.sock `
    wagoodman/dive:latest `
    hello-world
```

See [dive](https://github.com/wagoodman/dive)

### Some runtime environments

```
docker run --rm microsoft/dotnet:2.1-runtime dotnet --info
docker run --rm python:3.7-alpine3.7 python -VV

docker run -it --rm --volume=C:/Users/dev/Temp:/data mcr.microsoft.com/dotnet/core/runtime:2.2 bash
```

### Install portainer

```
docker volume create portainer_data
docker run -d \
    --name=portainer \
    --restart unless-stopped \
    -p 9000:9000 \
    -v /var/run/docker.sock:/var/run/docker.sock \
    -v portainer_data:/data \
    portainer/portainer
```

To manage remote docker hosts:

* Expose docker daemon api to tcp

```
vi /etc/docker/daemon.json
{
  "hosts": ["unix:///var/run/docker.sock", "tcp://0.0.0.0:2375"]
}
```

* Add endpoint
    * Name: remote_dockerhost
    * Url: 192.168.1.110:2375
    * Public IP: 192.168.1.110


### Setup Alpine Docker Host

* Download the "virtual" distribution [HERE](https://alpinelinux.org/downloads/)
* Login with user `root` without password
* Run `setup-alpine` to install it
    * When asked, select `sys` mode
* Enable root ssh access by editing `/etc/ssh/sshd_config` and adding `PermitRootLogin yes` [REF](https://askubuntu.com/a/489034)
* Setup Docker by following [THIS](https://wiki.alpinelinux.org/wiki/Docker)
* Comment out the last line in file `/etc/inittab` to avoid log spamming [REF](https://bugs.alpinelinux.org/issues/9324)
* Setup corporate HTTP/HTTPS proxy if needed
    * Apply the following patch to make Docker Daemon use the configured proxy: [openrc docker init does not use system proxy](https://gitlab.alpinelinux.org/alpine/aports/issues/8726)


```sh
setup-proxy http://my.proxy.com:80

apk update
apk add ca-certificates
mv ./MyProxyRootCA.cer /usr/local/share/ca-certificates/
update-ca-certificates

# To confirm that the certificate has been added
cat /etc/ssl/certs/ca-certificates.crt
```
* Check and set timer

```
date --utc -Iseconds
date --utc --set 11:43:40
```

* Configure Syslog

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

### Aggregate container loggingwith fluentd

* Create configuration for fluentd

```
vi /root/experiments/fluent.conf

<source>
  @type forward
</source>

# for tag=json parse log entry as JSON
<filter json>
  @type parser
  key_name log
  reserve_data true
  reserve_time true
  remove_key_name_field true
  <parse>
    @type json
    # time_key t
    # time_format %iso8601
    # utc
  </parse>
</filter>

<match **>
  @type stdout
  # <format>
  #   @type json
  # </format>
</match>
```

* Run fluentd

```
docker run --rm -it \
    -p 24224:24224 \
    -p 24224:24224/udp \
    -v /root/experiments/fluent.conf:/fluentd/etc/fluent.conf \
    fluent/fluentd:v1.7-1
```

* Test raw log entry

```
docker run --rm -it \
    --name container_with_raw_logs \
    --log-driver fluentd \
    --log-opt tag=raw \
    --log-opt fluentd-sub-second-precision=true \
    alpine \
    echo 'Some thing'
```

* Test JSON log entry

```
docker run --rm -it \
    --name container_with_json_logs \
    --log-driver fluentd \
    --log-opt tag=json \
    --log-opt fluentd-sub-second-precision=true \
    alpine \
    echo '{\"t\":\"2020-01-03T08:48:34.5328711Z\",\"m\":\"Hello World\"}'
```

* Use Fluent-Bit

```
docker run --rm -it \
  -p 24224:24224 -p 24224:24224/udp \
  fluent/fluent-bit \
  /fluent-bit/bin/fluent-bit -i forward -o stdout

docker run --rm -it \
  --log-driver fluentd --log-opt tag=raw --log-opt fluentd-address=127.0.0.1:24224 --log-opt fluentd-sub-second-precision=true \
  alpine \
  echo 'Some thing'
```

