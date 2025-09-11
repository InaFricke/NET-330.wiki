# Lab 3-3 DHCP Server in Packet Tracer

VLAN ID | VLAN Name | Host Count | Network | Router/Gateway | Broadcast
-- | -- | -- | -- | -- | --
200 | StuWireless | 900 | 10.29.0.0/22 | 10.29.0.1 | 10.29.3.255
210 | FSWireless | 650 | 10.29.4.0/22 | 10.29.4.1 | 10.29.7.255
110 | Student | 450 | 10.29.8.0/23 | 10.29.8.1 | 10.29.9.255
250 | Management | 25 | 10.29.10.0/24 | 10.29.10.1 | 10.29.10.255
100 | FacStaff | 200 | 10.29.11.0/24 | 10.29.11.1 | 10.29.11.255
130 | StuLab1 | 35 | 10.29.12.0/26 | 10.29.12.1 | 10.29.12.63
140 | StuLab2 | 35 | 10.29.12.64/26 | 10.29.12.65 | 10.29.12.127


### Configure the DHCP Server

Rename the generic server you enabled in the Lab Prep to DHCP-01
Go to the Services tab and enable DHCP
Change the Start Address of serverPool to 100 in the last octet
serverPool is the Default Pool and cannot be removed. 
You will use this pool for VLAN 1 Management