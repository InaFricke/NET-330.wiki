# Lab 2-1: Subnet Design

### Subnet Design

Start with the biggest networks (bottom to top)

VLAN ID | VLAN Name | Host Count | Network | Router/Gateway | Broadcast
-- | -- | -- | -- | -- | --
200 | StuWireless | 900 | 10.29.0.0/22 | 10.29.0.1 | 10.29.3.255
210 | FSWireless | 650 | 10.29.4.0/22 | 10.29.4.1 | 10.29.7.255
110 | Student | 450 | 10.29.8.0/23 | 10.29.8.1 | 10.29.9.255
250 | Management | 25 | 10.29.10.0/24 | 10.29.10.1 | 10.29.10.255
100 | FacStaff | 200 | 10.29.11.0/24 | 10.29.11.1 | 10.29.11.255
130 | StuLab1 | 35 | 10.29.12.0/26 | 10.29.12.1 | 10.29.12.63
140 | StuLab2 | 35 | 10.29.12.64/26 | 10.29.12.65 | 10.29.12.127

### Start Building Network in Packet Tracer

#### Edge configuration

1. Add VLANs to the vlan database

<img width="729" height="690" alt="{87CC1101-2A79-4491-8583-E71CEFEDAF9E}" src="https://github.com/user-attachments/assets/f44514b2-743b-493a-a5e9-604e2bd54034" />

East-01: 100, 110
East-02: 100, 110, 130
West-01: 100, 110
West-02: 100, 110, 140

2. check using `show run` in CLI exit config mode

#### ALL
`interface range FastEthernet 0/13-20`

`switchport access vlan 110`

`interface range FastEthernet 0/4-12`

`switchport access vlan 100`

#### East-02 
`interface range FastEthernet 0/21-24`

`switchport access vlan 130`

#### West-02
`interface range FastEthernet 0/21-24`

`switchport access vlan 140`

#### End user device configuration

Assign FacStaff PC's IP's from VLAN 100 (make sure netmask and gateway are correct)


Assign Student PC's IP's from VLAN 110


Assign Lab PC's appropriate IP's

#### Connect devices

Copper cross over for the CORE switches. Copper straight through.  

1. Verification that Step 1 is complete:

Ping devices on same vlan and same switch
Not able to ping different vlans or different switch


#### Configure Trunking

1. Add all the vlans to VLAN data base the core switches

100 FACStaff
110 Student
130 Lab1
140 Lab2

2. Connect the cables

3. On the Ethernet ports you used to connect, change it from acsess to trunk

<img width="694" height="342" alt="{3C52000B-7364-40EA-9FD0-DEB8D6D0F690}" src="https://github.com/user-attachments/assets/5869313a-2245-403d-b6e4-008642ac0ef0" />

#### Enable Routing
Use the router # in the chart 

```
interface vlan 100
ip address 10.29.11.1 255.255.255.0

interface vlan 110
ip address 10.29.8.1 255.255.254.0

interface vlan 130
ip address 10.29.12.1 255.255.255.192

interface vlan 140
ip address 10.29.12.65 255.255.255.192

```
## Troubleshooting

Helpfull commands:

 `ena`

`show run`

1. Add default gateways that match VLANs

<img width="395" height="115" alt="{31965997-7AB9-4BA5-B6FA-878360896DF6}" src="https://github.com/user-attachments/assets/cfb06ccb-5c1f-4f04-956f-c140db97aefa" />
