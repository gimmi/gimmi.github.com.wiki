### Installazione in Debian

```
apt-get update
apt-get -y install pure-ftpd
adduser --system --group ftp
mkdir /home/ftp/testuser
chown -R ftp:ftp /home/ftp
rm /etc/pure-ftpd/conf/MinUID
rm /etc/pure-ftpd/conf/PAMAuthentication
rm /etc/pure-ftpd/conf/UnixAuthentication
rm /etc/pure-ftpd/auth/*
echo 'yes' > /etc/pure-ftpd/conf/NoAnonymous
echo 'yes' > /etc/pure-ftpd/conf/NoTruncate
echo '/etc/pure-ftpd/pureftpd.pdb' > /etc/pure-ftpd/conf/PureDB
ln -sr /etc/pure-ftpd/conf/PureDB /etc/pure-ftpd/auth/50pure

pure-pw useradd testuser -u ftp -g ftp -d /home/ftp/testuser -m
pure-pw list
pure-pw show testuser
pure-pw userdel testuser -m

service pure-ftpd restart
```

### Abilitazione SSL di test

```
apt-get -y install ssl-cert
cat /etc/ssl/private/ssl-cert-snakeoil.key > /etc/ssl/private/pure-ftpd.pem
cat /etc/ssl/certs/ssl-cert-snakeoil.pem >> /etc/ssl/private/pure-ftpd.pem
echo '2' > /etc/pure-ftpd/conf/TLS
service pure-ftpd restart
```

### Visualizzazione log di accesso

```
more /var/log/messages | grep pure-ftpd
```

### Esecuzione da riga di comando (per test)

```
/usr/sbin/pure-ftpd --notruncate --noanonymous --login puredb:/etc/pure-ftpd/pureftpd.pdb --tls 2
```

### Links

* [Setting Up Pure-FTPd in Ubuntu](http://articlebin.michaelmilette.com/setting-up-pure-ftpd-in-ubuntu)
* [Pure-FTPd on Ubuntu](http://wiki.ggis.biz/index.php/Pure-FTPd_on_Ubuntu)
* [pure-ftpd-wrapper](http://manpages.ubuntu.com/manpages/wily/man8/pure-ftpd-wrapper.8.html)
* [Use temporary filename during upload in PureFTP](http://serverfault.com/a/608396)
* [Test your FTP server. Quick and easy](https://ftptest.net/)

### Insallation from sources (WIP)

```
wget https://download.pureftpd.org/pub/pure-ftpd/releases/pure-ftpd-1.0.42.tar.gz -P /tmp
tar zxvf /tmp/pure-ftpd-1.0.42.tar.gz -C /tmp
apt-get -y install build-essential libssl-dev
cd /tmp/pure-ftpd-1.0.42
./configure --help
./configure --with-altlog --with-tls --with-ftpwho --with-puredb --with-quotas --with-virtualchroot --with-rfc2640
make install-strip
```

`/etc/systemd/system/pure-ftpd.service`

```
[Unit]
Description=Pure-FTPd

[Service]
Type=simple
ExecStart=/usr/local/sbin/pure-ftpd --tls 2 --notruncate --noanonymous --login puredb:/etc/pureftpd.pdb

[Install]
WantedBy=multi-user.target
```