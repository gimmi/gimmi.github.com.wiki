### VMWare Addins on Linux

```
[root@iotedge ~]# vmware-toolbox-cmd -v
10.3.10.10540 (build-12406962)
[root@iotedge ~]# vmware-toolbox-cmd timesync status
Disabled
[root@iotedge ~]# vmware-toolbox-cmd help timesync
timesync: functions for controlling time synchronization on the guest OS
Usage: vmware-toolbox-cmd timesync <subcommand>

Subcommands:
   enable: enable time synchronization
   disable: disable time synchronization
   status: print the time synchronization status
```

### NAT Networking

Port forwarding

![](./VMWare-NAT-PortForward.png)

How To Assign A Static IP Address in NAT

See [HERE](https://medium.com/shehuawwal/how-to-assign-a-static-ip-address-to-a-vmware-workstation-vm-de7773f9ef19)

edit `C:\ProgramData\VMware\vmnetdhcp.conf`

```
# Fixed NAT address for VMDEV
host VMnet8 {
    hardware ethernet 00:0C:29:57:25:E5;
    fixed-address 192.168.213.5;
}

# Fixed NAT address for VMBECKHOFF
host VMnet8 {
    hardware ethernet 00:0C:29:7B:BA:32;
    fixed-address 192.168.213.6;
}
```