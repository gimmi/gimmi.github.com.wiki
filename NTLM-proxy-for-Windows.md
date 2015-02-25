* Scarica [CNTLM](http://cntlm.sourceforge.net/)
  * l'MSI di installazione dovrebbe installare in `C:\Program Files (x86)\Cntlm`
* Esegui `"C:\Program Files (x86)\Cntlm\cntlm.exe" -H -u ggherardi -d DOMAIN`, inserisci la password e copia i valori
* Edita `subl "C:\Program Files (x86)\Cntlm\cntlm.ini"`

````
Username ggherardi
Domain DOMAIN
# Password xxx
PassLM XXX
PassNT XXX
PassNTLMv2 XXX
Proxy proxy.domain.it:8090
Listen 8099
````

* Per lanciare il servizio dalla console, con i log verbosi

`cntlm.exe -v`

* Per utilizzare il proxy con git

`git config --global http.proxy 127.0.0.1:8099`

* Per utilizzare il proxy con applicazioni unix style

```
SET HTTP_PROXY=http://127.0.0.1:8099
SET HTTPS_PROXY=http://127.0.0.1:8099
```

