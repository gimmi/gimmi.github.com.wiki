### Creare utente di sistema

```
adduser --system activemq
chown -R activemq:users /opt/iungo-connector/activemq
su --login activemq --shell /bin/bash
```

### systemd

installare un servizio

```
cp activemq.service /etc/systemd/system/
systemctl enable activemq.service
systemctl start activemq.service
journalctl
```

Comandi utili

```
systemctl # Visualizza l'elenco dei servizi
systemctl daemon-reload # ricarica i servizi, da usare dopo la modifica dei file .service
systemctl status service.status # Visualizza lo stato del servizio
systemctl list-dependencies sshd.service # visuallizzazione ad albero delle dipendenze
```

### Disgnosi di rete

* Visualizzare le connessioni ative: `netstat -natp`
* Visualizzare i processi bindati alle porte IP: `netstat -tulpn`

### Tail di file multipli

```
tail -F -q /path/to/file1.log /path/to/file2.log
```

### Aggiungere gruppo ad utente

```
groups pi # show groupd for user 'pi'.
sudo usermod --append --groups debian-transmission pi # add group 'debian-transmission' to user 'pi'
```

### Spegnere la macchina

```
sudo shutdown -h now # spegne
sudo reboot # riavvia
```

### APT

```
apt-get -y purge packagename # Rimuove pacchetti e file di configurazione
apt-get -y autoremove # Rimuove i pacchett orfani
```