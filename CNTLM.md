* Scarica [CNTLM](http://cntlm.sourceforge.net/)
* Edita `C:\Program Files (x86)\Cntlm\cntlm.ini`

````
Username ggherardi
Domain DOMAIN
Proxy proxy.domain.it:8090
# Password xxx
Listen 8099
````

* Per fare un test

`cntlm.exe -M http://www.google.com`

* Per generare gli hash delle password

`cntlm -H`

* Per lanciare il servizio dalla console, con i log verbosi

`cntlm.exe -v`

* Per utilizzare il proxy con git

`git config --global http.proxy localhost:8099`
