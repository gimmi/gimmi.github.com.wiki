## Install on windows

* Unzip ruby x64 zip in C:\ruby
* Aggiungi C:\ruby\bin al PATH
* Unzip ruby chm C:\ruby\chm
* Unzip DevKit-mingw64-64 in C:\ruby\devkit
* cd C:\ruby\devkit
* ruby dk.rb init
* edit config.yml
* ruby dk.rb review
* ruby dk.rb install

## Install Gem behind firewall

````
gem install -p http://usr:pwd@proxy.domain.it:8090 bundler
````
