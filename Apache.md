### Windows DEV installation

* Prerequisite: [Microsoft Visual C++ 2015 Redistributable](https://www.microsoft.com/en-us/download/details.aspx?id=52685)
* Unzip [httpd-2.4.27-Win64-VC15.zip](https://www.apachelounge.com/download/VC15/binaries/httpd-2.4.27-Win64-VC15.zip) in `C:\Users\gimmi\tools\Apache24`
* edit `C:\Users\gimmi\tools\Apache24\conf\httpd.conf`
  * Replace `c:/Apache24` with `c:/Users/gimmi/tools/Apache24`
  * Change `Listen 80` to `Listen 127.0.0.1:80` to only allow local connections
* Lancia con il comando
  * Per installare come servizio: `httpd.exe -k install`

```
C:\Users\gimmi\tools\Apache24\bin\httpd.exe
```

* Go to http://localhost/
  * Should appear "It works!"
* Uncomment

```
LoadModule proxy_module modules/mod_proxy.so
LoadModule proxy_http_module modules/mod_proxy_http.so
```

* Add entries

```
ProxyPass "/context-path/" "http://localhost:8080/context-path/"
ProxyPassReverse "/context-path/" "http://localhost:8080/context-path/"
```