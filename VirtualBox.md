### Setup VirtualBox as a service

* Install [VBoxVmService](https://github.com/onlyfang/VBoxVmService) in `C:\VMs\VBoxVmService`
* Add system wide env var `VBOX_USER_HOME=C:\VMs\.VirtualBox`
* Move the content of `%HOME%\.VirtualBox` in `VBOX_USER_HOME`
* Edit the window service `VBoxVmService` to run at startup with the appropriate user
* Edit `C:\VMs\VBoxVmService\VBoxVmService.ini`

```
[Settings]
VBOX_USER_HOME=C:\VMs\.VirtualBox
RunWebService=no
PauseShutdown=5000

[Vm0]
VmName=dockerhost
ShutdownMethod=acpipowerbutton
AutoStart=yes
```

* Create a link to `C:\VMs\VBoxVmService\VmServiceTray.exe` in `shell:common startup`

### Convert VirtualBox to Hyper-V

```
"C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" clonemedium `
    --format VHD `
    "C:\temp\virtualbox.vdi" `
    "C:\temp\hyperv.vhd"
```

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

