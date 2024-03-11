## Networking for Virtual box
Use 2 nics for deployment. You can add nics only in power off state.
1. Adapter 1 will be default created by the VB with NAT setting.
2. 2 Adapter will have the settings " Attached to " Host only adapter" Name - " Virtual box Eth Adp"
Set the ip of Virtual box only adapter of the JS and use the same ip range in the VM for the 2 nic.

Nic details on JS for 2nd NIC to access the VM from JS.

```
Connection-specific DNS Suffix: 
Description: VirtualBox Host-Only Ethernet Adapter
Physical Address: ‎0A-00-27-00-00-0C
DHCP Enabled: No
IPv4 Address: 172.28.1.2
IPv4 Subnet Mask: 255.255.255.0
IPv4 Default Gateway: 172.28.1.1
IPv4 DNS Server: 
IPv4 WINS Server: 
NetBIOS over Tcpip Enabled: Yes
```

Use the above in nic2 of VM
For Wifi nic all will be default.

## Install openssh for new server.
`sudo apt-get openssh-server`

## Update the OS
`sudo apt update`