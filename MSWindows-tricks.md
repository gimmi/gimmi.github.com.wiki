### Abilitare ping

See [THIS](https://kb.iu.edu/d/aopy)

### Port forwarding

```
netsh interface portproxy show all
netsh interface portproxy add v4tov4 listenaddress=10.100.32.35 listenport=3389 connectaddress=10.0.2.15 connectport=3390
netsh interface portproxy delete v4tov4 listenaddress=10.100.32.35 listenport=3389
```

### Vedere chi occupa una porta IP

```
netstat -ano | find "12345"
```

### Vedere le ACL per gli URL di HTTP.SYS

```
netsh http show urlacl
```

Oppure scarica [QUESTO](http://httpsysmanager.codeplex.com/)