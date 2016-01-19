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
