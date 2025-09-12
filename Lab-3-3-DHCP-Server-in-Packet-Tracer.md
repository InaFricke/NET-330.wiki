# Lab 3-3 DHCP Server in Packet Tracer

It's working on everything on the east switch. I am not sure if the West is supposed to work.

* TURN DHCP SERVICES ON!!!!! 

* USE THE ROUTER'S IP, NOT THE DEFAULT GATEWAY AS THE HELPER ADDRESS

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

1. Rename the generic server you enabled in the Lab Prep to DHCP-01

2. Go to the Services tab and enable DHCP

3. Change the Start Address of serverPool to 100 in the last octet
serverPool is the Default Pool and cannot be removed. 
You will use this pool for VLAN 1 Management

<img width="700" height="475" alt="image" src="https://github.com/user-attachments/assets/9c8aa5de-fc26-4494-88d0-d4f413fa3890" />


4. Create a Pool for each of your FacStaff, Student, Lab1, and Lab2 VLANs
Default gateway is the router address for that VLAN (e.g. FacStaff, Student...)

Leave DNS at 0.0.0.0

Start IP address -the first IP that you want to assign (I suggest starting at 20,50, or 100)

Subnet Mask for that VLAN- get this correct!

Maximum Users - set this close to the requirements in your Subnet Table
TFTP leave at 0.0.0.0

<img width="1002" height="434" alt="image" src="https://github.com/user-attachments/assets/5653b1df-d92e-45fd-96a1-e81496967b2c" />



### Test DHCP

<img width="1156" height="1108" alt="image" src="https://github.com/user-attachments/assets/0515d7aa-0480-416b-9fbd-4fd67b11a0d8" />

1. Add a workstation directly to East-Core-Switch on VLAN1 (use FA0/4 or other open interface). Workstation should be able to get an IP address from the DHCP server (look at IP Configuration) -you can also try ipconfig /renew from the command line

## Configure DHCP Relay

1. East-Core-Switch is the router for your VLANs. Remember - DHCP requests are broadcasts and cannot cross a router without help!

2. To get DHCP broadcasts from your user VLANs (100, 110, 130, 140), you need to tell the router to forward them to your DHCP server.
This is done with the "ip helper-address" vlan interface configuration
On East-Core-Switch

`config`

`interface vlan100`

`ip helper-address 10.29.10.2`

<img width="278" height="209" alt="image" src="https://github.com/user-attachments/assets/a2369105-8323-4519-8933-94a086b8b649" />
