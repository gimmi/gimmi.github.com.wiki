### Development Profile

* Crea il profile `dev` andando su `about:profiles`
* Crea un link al profilo con la commandline `firefox.exe -p dev -no-remote`

### Configurazioni in `about:config`

```
extensions.pocket.enabled = false
extensions.screenshots.disabled = true
reader.parse-on-load.enabled = false
```

### Certificati di Windows

Per fare in modo che Firefox utilizzi i certificati di windows impostare il parametro

```
security.enterprise_roots.enabled=true
```

### ActiveDirectory/NTLM login

```
network.automatic-ntlm-auth.trusted-uris=http://site1:8080,https://site2
```

[LINK](https://superuser.com/a/664673/165108)