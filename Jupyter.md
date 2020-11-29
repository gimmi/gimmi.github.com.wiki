Run from docker

```
docker run -it --rm --name jupyter -p 8888:8888 `
    -v "$(Resolve-Path .):/home/jovyan/work" `
    jupyter/minimal-notebook
```