

### Configure Montreal (MTL) Site


#### MTL-Router Configuration:


```sh

enable
configure terminal
hostname MTL-Router

! Interface to Montreal LAN
 interface fastethernet 0/0
 ip address 172.16.20.1 255.255.255.0
 no shutdown
 exit

! Interface to BTV-Router
interface Serial0/1/0
 ip address 172.16.0.2 255.255.255.252
 clock rate 64000
 no shutdown
 exit

```

MTL Laptop Configuration:

IP Address: 172.16.20.2
Subnet Mask: 255.255.255.0
Default Gateway: 172.16.20.1


***

### Configure Burlington (BTV) Router

#### BTV-Router Configuration:


``` sh
enable
configure terminal
hostname BTV-Router

! Interface to MTL-Router
interface Serial0/1/0
 ip address 172.16.0.1 255.255.255.252
 no shutdown
 exit

! Interface to BTV-Dist-MultiLayer Switch
interface FastEthernet0/0
 ip address 172.16.10.1 255.255.255.0
 no shutdown
 exit
```

Check that MTL Laptop can ping 172.16.0.2


***

### Configure BTV Multi-Layer Switch

``` sh
enable
configure terminal
hostname BTV-Dist-Switch

! Enable IP routing on the switch
ip routing

! Create VLANs
vlan 5
 name Users
 exit
vlan 6
 name DataCenter
 exit
vlan 10
 name Core
 exit

! Configure VLAN interfaces (SVIs) with IP addresses
interface vlan 5
 ip address 172.16.5.1 255.255.255.0
 no shutdown
 exit

interface vlan 6
 ip address 172.16.6.1 255.255.255.0
 no shutdown
 exit

interface vlan 10
 ip address 172.16.10.2 255.255.255.0
 no shutdown
 exit

! Assign ports to VLANs (check cableing)

! Port to BTV-Router (uplink)
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
 exit

! Port to User-Laptop
interface FastEthernet0/2
 switchport mode access
 switchport access vlan 5
 exit

! Port to DataCenter-Station
interface FastEthernet0/3
 switchport mode access
 switchport access vlan 6
 exit
```
Laptop configuration

User-Laptop (connected to Fa0/2):

IP Address: 172.16.5.2
Subnet Mask: 255.255.255.0
Default Gateway: 172.16.5.1

DataCenter-Station (connected to Fa0/3):

IP Address: 172.16.6.2
Subnet Mask: 255.255.255.0
Default Gateway: 172.16.6


***

## Configure OSPF

#### BTV router

```sh
enable
configure terminal
router ospf 1
 network 172.16.0.0 0.0.0.3 area 0
 network 172.16.10.0 0.0.0.255 area 0
 exit
```

#### MTL router

```sh
enable
configure terminal
router ospf 1
 network 172.16.0.0 0.0.0.3 area 0
 network 172.16.20.0 0.0.0.255 area 0
 exit
```

#### BTV-Dist MLS

```sh

enable
configure terminal
router ospf 1
 network 172.16.5.0 0.0.0.255 area 0
 network 172.16.6.0 0.0.0.255 area 0
 network 172.16.10.0 0.0.0.255 area 0
 exit

```

***

Error: I forgot to put VLAN 10 on BTV-DIST-MLS

### Screenshot of  "sh ip route" on BTV-Router

<img width="816" height="520" alt="image" src="https://github.com/user-attachments/assets/00e131bd-05ab-42b3-8e25-5a5e7c016480" />

### Screenshot of "sh ip route" on MTL-Router

<img width="766" height="496" alt="image" src="https://github.com/user-attachments/assets/836440b7-ddd5-4f4d-a61c-ea13f33f2a30" />

### Screenshot of User Laptop pinging Montreal Laptop

<img width="2886" height="1412" alt="image" src="https://github.com/user-attachments/assets/88cf1ceb-938f-4f4f-8f7b-3c6cd38bc13a" />


