### Setup in windows

* Crea la VM Virtualbox che ospite le istanze docker

```
docker-machine create --driver virtualbox default
docker-machine ls
```

* Inizializza la shell corrente in modo che il comando `docker` utilizzi la VM appena creata

```
"C:\Program Files\Docker Toolbox\docker-machine" env default
```

* Verifica il funzionamento di Docker lanciando `hello-world`

```
docker run debian:8 /bin/echo 'Hello world!'
```

* Spegni e rimuovi la VM

```
docker-machine rm default
```

* Links
  * [Docker for Windows not working](http://stackoverflow.com/a/32059408)
  * [Hello world in a container](https://docs.docker.com/engine/userguide/containers/dockerizing/)