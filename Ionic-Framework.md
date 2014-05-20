NPM Setup
=========

Impostazione proxy standard per la commandline:

````
SET PROXY=http://login:pass@proxy.company.com:8080
SET NODE_TLS_REJECT_UNAUTHORIZED=0
````

Alternativa specifica di NPM

````
npm config set proxy http://login:pass@proxy.company.com:8080
npm config set https-proxy http://login:pass@proxy.company.com:8080
````

Ionic Setup
===========

Se dietro a proxy (vedi [#30](https://github.com/driftyco/ionic-cli/issues/30))

````
SET PROXY=http://login:pass@proxy.company.com:8080
SET NODE_TLS_REJECT_UNAUTHORIZED=0
````

````
md test
cd test
npm -g install cordova
npm -g install ionic
ionic start myApp sidemenu
````
