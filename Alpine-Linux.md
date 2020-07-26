---
tags: [linux]
title: Alpine-Linux
created: '2020-07-25T13:20:04.453Z'
modified: '2020-07-25T14:53:05.372Z'
---

### Configure Proxy

Copy `CustomRootCA.cer` to alpine

```
scp CustomRootCA.cer root@X.X.X.X:/usr/local/share/ca-certificates/
```

Execute the following

```sh
setup-proxy http://my.proxy:80

update-ca-certificates

# To confirm that the certificate has been added
cat /etc/ssl/certs/ca-certificates.crt

reboot
```
Apply the following patch to make Docker Daemon use the configured proxy: [openrc docker init does not use system proxy](https://gitlab.alpinelinux.org/alpine/aports/issues/8726)

### Check and set timer

```
date --utc -Iseconds
date --utc --set 2020.05.13-06:13:00
```

### Change hostname

```
vi /etc/hostname
vi /etc/hosts
```
