### Ubuntu guest additions

```
sudo apt-get install build-essential linux-headers-$(uname -r) xserver-xorg xserver-xorg-core
sudo mount /dev/cdrom /media/cdrom
sudo /media/cdrom/VBoxLinuxAdditions.run
sudo reboot
```
Aggiungere la shared folder dal menu

```
sudo mount -t vboxsf share ~/host
```

* [How do I install Guest Additions in a VirtualBox VM?](http://askubuntu.com/questions/22743)
* [Error: kernel headers not found](http://askubuntu.com/a/98428)

