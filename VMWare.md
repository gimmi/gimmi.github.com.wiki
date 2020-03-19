### NAT Networking

How To Assign A Static IP Address in NAT

```
# -- HANDMADE -----------------------------------------------------------------
# See https://medium.com/shehuawwal/how-to-assign-a-static-ip-address-to-a-vmware-workstation-vm-de7773f9ef19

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
# -----------------------------------------------------------------------------
```