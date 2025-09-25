# Lab 5-1: Small Enterprise-Class Lab

### Pre-Lab: 

1. Open Packet Tracer and go to - Options - Preferences - Miscellaneous

2. Set Auto File Backup Interval to 1 minute

<img width="207" height="66" alt="{C0CD3204-5673-40E6-81B3-630E8576305C}" src="https://github.com/user-attachments/assets/5ba21e5f-b028-43f5-9e07-3276a6d1233a" />

3. Save your workspace as NET-330-Lab-5-1-name. You need to save the file before auto backup starts working

# Design

### SUBMIT Subnet Table 10.12.0.0/8

| IPs Needed | VLAN Name | VLAN ID | Network Address | Subnet Mask | Host Range | Default Gateway | DHCP Pool Range |
|------------|-----------|---------|-----------------|-------------|------------|-----------------|-----------------|
| 300 | Office | 10 | 10.12.0.0 | 255.255.254.0 | 10.12.0.1-10.12.1.254 | 10.12.0.1 |  10.12.0.10 - 10.12.1.240 |
| 300 | Clinic | 20 | 10.12.2.0 | 255.255.254.0 | 10.12.2.1-10.12.3.254 | 10.12.2.1 | 10.12.2.10-10.12.3.240 |
| 300 | Visitor | 30 | 10.12.4.0 | 255.255.254.0 | 10.12.4.1-10.12.5.254 | 10.12.4.1 | 10.12.4.10-10.12.5.240 |
| 150 | Counseling | 40 | 10.12.6.0 | 255.255.255.0  | 10.12.6.1-10.12.6.254 | 10.12.6.1 | 10.12.6.10 - 10.12.6.240 |
| 150 | Default | 1 | 10.12.7.0 | 255.255.255.0  | 10.12.7.1-10.12.7.254| 10.12.7.1 | 10.12.7.10-10.12.7.240 |


### SUBMIT Packet Tracer workspace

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



3. North Wing switch and South Wing switch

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

4. Data-Center Core (all should be access vlan 1)

5. DHCP server

IP: 10.12.7.3
Default GW: 10.12.7.1

<img width="708" height="289" alt="{AE872D29-1BC3-4488-A947-C598CD42EA2E}" src="https://github.com/user-attachments/assets/a7af39aa-dae2-4793-ba4f-8bf846d8ceb3" />

Services > DHCP > Service check `on`

<img width="690" height="630" alt="{842B831C-416D-4CF7-A736-49FB79ADA0E9}" src="https://github.com/user-attachments/assets/6f446c7e-f374-4af0-b6d8-86cd355383df" />

6. In the hospital router set the ip helper address

<img width="459" height="265" alt="{B92AD6F6-72ED-4AE0-9499-EC21C9644B2C}" src="https://github.com/user-attachments/assets/af8e9294-4534-434c-9bd3-2d00525bded5" />

7. I tried connecting PC's the DHCP failed so I switched the DataCenters connection to the hospital router to trunk and it works 

## SUBMISSION: Screenshot of a PC with proper DHCP address (config page in PT)

<img width="700" height="416" alt="{3B38C637-7649-4570-9CAC-63EBFCF6C91A}" src="https://github.com/user-attachments/assets/9caba8fe-b23b-41db-8d23-e224b4cbd5a5" />

## SUBMISSION: Screenshot of PC's on different subnets pinging one another

<img width="1066" height="641" alt="{E4561AB4-16CE-4CDB-922F-E6BC73A42E0B}" src="https://github.com/user-attachments/assets/1d283589-f33a-4868-91bf-c4337e456483" />

## SCREENSHOT: North PC pinging South PC

<img width="934" height="1157" alt="{6112C244-C782-4E58-9AC9-EF6FABF7093F}" src="https://github.com/user-attachments/assets/766f62b5-d7a0-4254-930c-23b50a15765a" />

### Configure DNS

* DNS server IP: 10.12.7.4 DGW:10.12.7.1

* Connect to Data-Center-Core (trunk port)

* Enable DNS services

Create A Records for your two servers:

* dns.twelve.com 

* dhcp.twelve.com 

<img width="540" height="355" alt="image" src="https://github.com/user-attachments/assets/f7e54f36-200c-4872-8ae7-724e4526057c" />

Update DHCP server to assign DNS server to clients

<img width="506" height="225" alt="image" src="https://github.com/user-attachments/assets/62cba3b1-dcb6-4fa8-b9ae-b866238938ba" />

Verify that clients can resolve server IP's
SUBMIT: Screenshot of successful DNS resolution

<img width="510" height="687" alt="image" src="https://github.com/user-attachments/assets/790b60bb-57b7-461c-bf7c-e208b6438502" />

