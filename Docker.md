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
docker run hello-world
```

* Spegni e rimuovi la VM

```
docker-machine rm default
```