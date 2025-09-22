# Lab 5-1: Small Enterprise-Class Lab

### Pre-Lab: 

1. Open Packet Tracer and go to - Options - Preferences - Miscellaneous

2. Set Auto File Backup Interval to 1 minute

<img width="207" height="66" alt="{C0CD3204-5673-40E6-81B3-630E8576305C}" src="https://github.com/user-attachments/assets/5ba21e5f-b028-43f5-9e07-3276a6d1233a" />

3. Save your workspace as NET-330-Lab-5-1-name. You need to save the file before auto backup starts working

# Design

### Subnet Table 10.12.0.0/8

| IPs Needed | VLAN Name | VLAN ID | Network Address | Subnet Mask | Host Range | Default Gateway | DHCP Pool Range |
|------------|-----------|---------|-----------------|-------------|------------|-----------------|-----------------|
| 300 | Office | 10 | 10.12.0.0 | 255.255.254.0 | 10.12.0.1-10.12.1.254 | 10.12.0.1 |  10.12.0.10 - 10.12.1.240 |
| 300 | Clinic | 20 | 10.12.2.0 | 255.255.254.0 | 10.12.2.1-10.12.3.254 | 10.12.2.1 | 10.12.2.10-10.12.3.240 |
| 300 | Visitor | 30 | 10.12.4.0 | 255.255.254.0 | 10.12.4.1-10.12.5.254 | 10.12.4.1 | 10.12.4.10-10.12.5.240 |
| 150 | Counseling | 40 | 10.12.6.0 | 255.255.255.0  | 10.12.6.1-10.12.6.254 | 10.12.6.1 | 10.12.6.10 - 10.12.6.240 |
| 150 | Default | 1 | 10.12.7.0 | 255.255.255.0  | 10.12.7.1-10.12.7.254| 10.12.7.1 | 10.12.7.10-10.12.7.240 |


### Packet Tracer workspace

<img width="1210" height="1047" alt="{48A29BBA-7C94-4A65-ADFB-9DDECD5911AE}" src="https://github.com/user-attachments/assets/28d0a595-5f6c-44fc-918b-351f06a0f883" />

# Build

1. Hospital router

Create vlans: Do the following for all vlans 10-40

```sh
Switch(config)#vlan 10
Switch(config-vlan)#name Office
Switch(config-vlan)#exit
```


Assign IP Addresses to VLAN Interfaces: Do the following for all vlans 10-40 and 1

```sh
Switch(config)#interface vlan 10
Switch(config-if)#ip address 10.12.0.1 255.255.254.0
Switch(config-if)#no shutdown
Switch(config-if)#exit
```

Turn on trunk ports gig1 and gig0 and eth0

2. North-Core and South-Core

``` sh
enable
configure terminal

vlan 10
name Office
exit

vlan 20
name Clinic
exit

vlan 30
name Visitor
exit

vlan 40
name Counseling
exit

```

Turn on trunk ports On FastEthernet0/2 for north and south core



3. North Wing switch

* Add vlans like above

```sh
hostname NorthWing-Switch

Switch(config)#interface fa0/1
Switch(config-if)#switchport mode trunk
Switch(config-if)#switchport trunk allowed vlan 1,10,20,30,40
Switch(config-if)#exit

! Configure VLAN assignments for Clinic (6 ports)
Switch(config)#interface range fa0/2- fa0/7
Switch(config-if-range)#switchport mode access
Switch(config-if-range)#switchport access vlan 20
Switch(config-if-range)#exit

! Configure VLAN assignments for Visitor (4 ports)
Switch(config)#interface range fa0/8 - fa0/11
Switch(config-if-range)#switchport mode access
Switch(config-if-range)#switchport access vlan 30
Switch(config-if-range)#exit

! Configure VLAN assignments for Office (6 ports)
Switch(config)#interface range fa0/12 - fa0/17
Switch(config-if-range)#switchport mode access
Switch(config-if-range)#switchport access vlan 10
Switch(config-if-range)#exit

Switch#show vlan brief

```
<img width="588" height="254" alt="{07B87A6C-DCE7-45EC-AE46-F87227130B0D}" src="https://github.com/user-attachments/assets/525859b7-36e2-474b-9969-5d6c02438310" />


