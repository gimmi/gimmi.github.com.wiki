### Development Profile

* Crea il profile `dev` andando su `about:profiles`
* Crea un link al profilo con la commandline `firefox.exe -p dev -no-remote`

### Configurazioni

* Imposta `extensions.pocket.enabled=false` in `about:config`
* Imposta `extensions.screenshots.disabled=true` in `about:config`

### Certificati di Windows

Per fare in modo che Firefox utilizzi i certificati di windows impostare il parametro

```
security.enterprise_roots.enabled=true
```