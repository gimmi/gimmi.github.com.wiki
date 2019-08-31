### Installazione Raspbian with PIXEL ed accesso VNC

* Scarica [Image with PIXEL desktop based on Debian Jessie](https://downloads.raspberrypi.org/raspbian_latest)
* Scarica [Win32DiskImager](https://sourceforge.net/projects/win32diskimager/files/Archive/Win32DiskImager-0.9.5-binary.zip/download)
* Scarica [RealVNC Viewer Win x64 zip](https://www.realvnc.com/download/file/viewer.files/VNC-Viewer-6.0.1-Windows-64bit.zip)
* Crea un file vuoto `ssh` nella root della SDCard per attivare l'accesso SSH [LINK](https://www.raspberrypi.org/blog/a-security-update-for-raspbian-pixel)
* Fai il boot e accedi tramite `ssh pi@raspberrypi` password `raspberry`
* Lanciare `sudo raspi-config`, eseguire queste configurazioni oltre a quelle relative a Raspbian Lite
  * Interfacing options -> VNC: ON
  * Boot options -> Splashscreen: OFF
  * Boot options -> Desktop/CLI -> Desktop Autologin
  * Advanced options -> Resolution: 1280x720@60Hz

### Installazione Raspbian Lite

* [Differences between Raspbian Jessie and Raspbian Jessie Lite](http://raspberrypi.stackexchange.com/questions/39932)
* [installing operating system images using windows](https://www.raspberrypi.org/documentation/installation/installing-images/windows.md)

### Prima connesione

La scheda di rete e' impostata per utilizzare il DHCP, connettersi via SSH con PuTTY. Per identificare l'indirizzo assegnato cercare nella interfaccia di amministrazione del router `raspberrypi`

* Username: pi
* Password: raspberry

Cambiare password all'utente `pi` e abilitare il login come `root`

```
passwd # assegna una nuova password all'ultente 'pi'
sudo passwd root # Imposta una password per 'root'
sudo nano /etc/ssh/sshd_config
    PermitRootLogin yes
sudo reboot
# esegui il login come 'root'
```

```
raspi-config
```

Eseguire i seguenti settaggi:
* Expand Filesystem
* Change User Password
* Change locale to en_US.UTF8
* Change timezone to Europe/Rome
* Change Wi-fi Country to IT
* Advanced Options -> Memory Split -> 16
  * It is how much of your RAM is available for running program's and how much is used by the GPU (Graphics Processor Unit).

Riavvia con `reboot`

### Aggiornamento OS/FW

```
apt-get update
apt-get upgrade
apt-get dist-upgrade
apt autoremove
reboot
```

[LINK](http://www.raspberrypi.org/documentation/raspbian/updating.md)

### Connessione al NAS (SMB share)

```sh
sudo apt-get update
sudo apt-get install samba samba-common-bin smbclient cifs-utils

# test connection to SMB share
sudo mount -t cifs //fritz.nas/FRITZ.NAS/Inateck-Storage-01 /mnt/fritznas -o vers=1.0,username=nasuser,password=***
sudo umount /mnt/fritznas

# set connection to setup on boot
sudo nano /etc/fstab
//fritz.nas/FRITZ.NAS/Inateck-Storage-01 /mnt/fritznas cifs vers=1.0,username=nasuser,password=***,nofail,x-systemd.automount,x-systemd.requires=network-online.target,x-systemd.device-timeout=1 0
sudo mount -av
```

### Installazione BitTorrent client

```sh
sudo apt-get update
sudo apt-get install transmission-daemon
sudo systemctl stop transmission-daemon

sudo nano /etc/transmission-daemon/settings.json
{
    "download-dir": "/mnt/fritznas/torrent",
    "incomplete-dir": "/var/lib/transmission-daemon/downloads",
    "incomplete-dir-enabled": true,
    "rpc-username": "transmission",
    "rpc-password": "***",
    "rpc-whitelist-enabled": false,
    "rpc-host-whitelist-enabled": false,
    "speed-limit-up-enabled": true,
}

sudo systemctl start transmission-daemon

```

Web interface is available here: http://raspberrypi:9091/transmission

### Setup KODI in Raspbian Lite

```
sudo raspi-config
# Advanced Options -> Memory Split -> 256

sudo apt-get install -y kodi kodi-pvr-iptvsimple
```

Per fare in modo che kodi venga avviato al boot, segui [QUESTO](https://raspberrypi.stackexchange.com/a/81796/26996)

### Server DLNA

```
apt-get -y install minidlna
nano /etc/minidlna.conf
    media_dir=/opt/deluged/Downloads
    friendly_name=RasPI
service minidlna force-reload
```

### Assegnazione IP statico

Sostituisci

```
iface eth0 inet dhcp
```

con

```
iface eth0 inet static
address 192.168.1.2
netmask 255.255.255.0
network 192.168.1.0
broadcast 192.168.1.255
gateway 192.168.1.1
```

Riavvia con `sudo reboot` e quindi connettiti con SSH ad `address`

[LINK](https://www.modmypi.com/blog/tutorial-how-to-give-your-raspberry-pi-a-static-ip-address)

### Setup share di rete

```
sudo apt-get install samba samba-common-bin
sudo smbpasswd -a pi
sudo nano /etc/samba/smb.conf
```

modifica

```
[homes]
  read only = no
```

riavvia il servizio con `sudo service samba restart`. La directory `/home/pi` sara disponibile all'indirizzo `\\192.168.1.2\pi`

### Setup Python 2.7

Python 2.7 e' la versione di default.

```
apt-get install python-virtualenv
```

### DynDNS

Crea un virtualenv per il programma

```
virtualenv ddns
```

scarica [questo gist](https://gist.github.com/gimmi/a30ae1b5737ee86523cc). Aggiungi l'esecuzione ogni ora:

```
crontab -e
```

aggiungi la riga:

```
0 * * * * env GODADDY_PASSWORD=secret LIBERO_PASSWORD=secret LIBERO_EMAIL=me@libero.it FATAL_EMAIL=me@gmail.com /home/pi/ddns/bin/python /home/pi/ddns/sync.py
```

[LINK](https://saschpe.wordpress.com/2013/11/12/godaddy-dyndns-for-the-poor)

### Webserver

Apache dovrebbe essere gia installato, se non lo e' segui [questa](http://www.raspberrypi.org/documentation/remote-access/web-server/apache.md) guida. e' necessario impostare un "port forward" sul router per la porta 80 e 443

### Shell via webserver

Installazione e configurazione shellinabox:

```
sudo apt-get install shellinabox
sudo nano /etc/default/shellinabox
	SHELLINABOX_ARGS="--localhost-only --disable-ssl"
sudo service shellinabox restart
```

Opzione 1: creazione di un certificato self-signed:

```
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
-keyout /etc/ssl/private/gherardi.me.key \
-out /etc/ssl/certs/gherardi.me.pem
```

Opzione 2: creazione di un certificato:

```
sudo openssl req -new -sha1 -newkey rsa:2048 -nodes \
-subj '/O=Gherardi/OU=Gian Marco/CN=gherardi.me' \
-keyout /etc/ssl/private/gherardi.me.key \
-out ~/gherardi.me.csr
```

Registra su [StartSSL](https://www.startssl.com/) il file `~/gherardi.me.csr`, e genera il file `/etc/ssl/certs/gherardi.me.pem`. Non tutti i browser hanno il certificato intermedio StartCom (per esempio Firefox o Chrome Android), quindi e' consigliabile scaricare il file ed includerlo con il settaggio `SSLCertificateChainFile`

configurazione apache:

```
sudo mkdir /etc/apache2/ssl
sudo openssl req  -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/apache2/ssl/gherardi.me.key -out /etc/apache2/ssl/gherardi.me.crt

sudo nano /etc/apache2/sites-available/default-ssl
    <VirtualHost *:443>
        SSLEngine on
        SSLCertificateFile /etc/ssl/certs/gherardi.me.pem
        SSLCertificateKeyFile /etc/ssl/private/gherardi.me.key
        SSLCertificateChainFile /etc/ssl/certs/StartCom_Class_1_Primary_Intermediate_Server_CA.pem

        <Location /shell>
            ProxyPass http://localhost:4200/
        </Location>
    </VirtualHost>

sudo a2enmod proxy
sudo a2enmod proxy_http
sudo a2enmod ssl
sudo a2ensite default-ssl
sudo service apache2 restart
```

Verificare la configurazione SSL tramite [questo sito](http://www.networking4all.com/en/support/tools/site+check/)

La shell dovrebbe essere disponibile all'indirizzo https://192.168.1.2/shell

[LINK](https://www.digitalocean.com/community/tutorials/how-to-create-a-ssl-certificate-on-apache-for-debian-7), [LINK](http://serverfault.com/questions/567320), [LINK](https://scottlinux.com/2010/12/15/shellinabox-with-apache-authentication-over-https-443/), [LINK](http://blog.remibergsma.com/2013/03/15/always-available-linux-terminal-shell-in-a-box-on-raspberry-pi/), [LINK](http://www.microhowto.info/howto/configure_apache_as_a_reverse_proxy.html), [LINK](https://www.digitalocean.com/community/tutorials/how-to-use-apache-http-server-as-reverse-proxy-using-mod_proxy-extension), [LINK](http://www.onlamp.com/2008/03/04/step-by-step-configuring-ssl-under-apache.html)

### WebDav

```
a2enmod dav_fs
a2enmod dav

mkdir /home/pi/webdav
sudo chgrp www-data /home/pi/webdav
chmod g+w /home/pi/webdav

sudo htpasswd -c /etc/apache2/webdav-passwd pi

sudo nano /etc/apache2/sites-available/default-ssl
    Alias /webdav /home/pi/webdav
    <Location /webdav>
        Dav On
        AuthType Basic
        AuthName "WebDav access"
        AuthUserFile /etc/apache2/webdav-passwd
        Require valid-user
    </Location>

sudo service apache2 restart
```

E' possibile mappare in Windows un nuovo network drive puntando all'indirizzo `https://192.168.1.2/webdav` utilizzando `pi` come utente. Sembra che non sia possibile editare i files in place, deve essere una limitazione di Windows.

[How To Configure WebDAV Access with Apache on Ubuntu 12.04](https://www.digitalocean.com/community/tutorials/how-to-configure-webdav-access-with-apache-on-ubuntu-12-04)

### *WIP* Installazione Python 3.4 

```
sudo apt-get install libsqlite3-dev
sudo apt-get install sqlite3 # for the command-line client
sudo apt-get install bzip2 libbz2-dev
sudo apt-get install libssl-dev openssl

curl -O https://www.python.org/ftp/python/3.4.2/Python-3.4.2.tgz
tar -zxvf Python-3.4.2.tgz
cd Python-3.4.2
./configure --prefix=/opt/python34 --with-ensurepip=install
make
make test
sudo make install
```

[LINK](http://askubuntu.com/questions/244544/how-do-i-install-python-3-3)

### PostgreSQL

```
sudo apt-get install postgresql postgresql-client
sudo -u postgres psql
sudo -u postgres psql
    ALTER ROLE postgres WITH ENCRYPTED PASSWORD 'postgres';
    \q
sudo nano /etc/postgresql/9.1/main/postgresql.conf
    listen_addresses = '*'
sudo nano /etc/postgresql/9.1/main/pg_hba.conf
    host all all 192.168.1.0/24 md5
sudo service postgresql restart
```

[LINK](http://www.stuartellis.eu/articles/postgresql-setup/)

### Random links

[Emulating a Raspberry Pi in Windows](http://techny.tumblr.com/post/36589722093/quick-guide-on-emulating-a-raspberry-pi-in-windows)

[Getting started with the Raspberry Pi 2, for .NET developers](http://j.tlns.be/2015/02/getting-started-with-the-raspberry-pi-2-for-net-developers/)