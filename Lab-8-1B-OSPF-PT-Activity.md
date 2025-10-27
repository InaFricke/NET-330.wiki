### Configuring OSPF in Packet Tracer

| Network Name | Network Address | Subnet Mask | Default Gateway | Router acting as Gateway |
|---|---|---|---|---|
| Border-to-Data Center | 10.29.1.0 | 255.255.255.248 | 10.29.1.1 | Border |
| East-Router2 to Data Center | 10.29.1.20 | 255.255.255.252 | 10.29.1.21 | East-Router |
| DataCenter-to WestRouter4 | 10.29.1.32 | 255.255.255.252 | 10.29.1.33 | Data Center-Router |
| East | 10.29.20.0 | 255.255.255.0 | 10.29.20.1 | East-Router |
| West | 10.29.40.0 | 255.255.255.0 | 10.29.40.1 | West-Router |


***
West PC: 
IP: 10.29.40.5
Default GW: 10.29.40.1/24

East PC: 
IP: 10.29.20.5
Default GW: 10.29.20.1/24


***

## Border Router 1

```sh
enable
configure terminal
hostname Ina-BorderRouter

 interface gigabitethernet 0/0
 ip address 10.29.1.1 255.255.255.248
 no shutdown
 exit

```

## DataCenterRouter 3
```sh
enable
configure terminal
hostname Ina-DataCenterRouter

 !to west
interface gigabitethernet 0/1
 ip address 10.29.1.33 255.255.255.252
 no shutdown
 exit

!to border
interface GigabitEthernet0/2
ip address 10.29.1.2 255.255.255.248
no shutdown
exit

!east to data
interface GigabitEthernet0/0
ip address 10.29.1.22 255.255.255.252
no shutdown
exit

```

## East-Router2

```sh
enable
configure terminal
hostname Ina-EastRouter2

!east to data
interface GigabitEthernet0/0
ip address 10.29.1.21 255.255.255.252
no shutdown
exit

!east
interface GigabitEthernet0/1
ip address 10.29.20.1 255.255.255.0
no shutdown
exit

```

## West-Router4

```sh
enable
configure terminal
hostname Ina-WestRouter4

!west
interface GigabitEthernet0/1
ip address 10.29.40.1 255.255.255.0
no shutdown
exit

!west to data
interface GigabitEthernet0/0
ip address 10.29.1.34 255.255.255.252
no shutdown
exit
```

***

## Configure OSPF on all the routers: 

### Border Router 1

```sh
ena
configure terminal 
router ospf 1
network 10.29.1.0 0.0.0.7 area 0
exit
``` 
### East Router 2

```sh
ena
configure terminal 
router ospf 1
network 10.29.1.20 0.0.0.3 area 0

network 10.29.20.0 0.0.0.255 area 0
exit
```
### DataCenter Router 3

```sh
ena
configure terminal 
router ospf 1
network 10.29.1.0 0.0.0.7 area 0
network 10.29.1.20 0.0.0.3 area 0
network 10.29.1.32 0.0.0.3 area 0
exit
```
### West Router 4

```sh
ena
configure terminal 
router ospf 1
network 10.29.1.32 0.0.0.3 area 0
network 10.29.40.0 0.0.0.255 area 0
exit
```
Create OSPF instance (router ospf instance_number)  [1 is fine]
Tell it to advertise on Area 0 all its (the router you are on) directly connected networks 
#(config-router) network network_address wildcard_mask area 


 
## Deliverables

1. Successful ping of East and West PC

<img width="734" height="656" alt="{F9594289-AB4B-49F2-9205-BDD2B122B25E}" src="https://github.com/user-attachments/assets/b525eb6d-d430-4b1e-b531-c4abf8c77661" />

2. Output of "sh ip route" on Data Center Router (this should show that all of the networks are in the table, with East and West acquired through OSPF)

<img width="590" height="292" alt="{D36F21EF-D02B-4535-B0DF-D83646D5A4DE}" src="https://github.com/user-attachments/assets/23900c87-bec7-44c4-b121-26a7a8b0a565" />

3. Output of "sh ip route" on East Router

<img width="565" height="281" alt="{88E460D8-2ECF-4B07-B8C4-675985FD1279}" src="https://github.com/user-attachments/assets/f3c8da92-18b9-4674-8260-14b6cb63b7ae" />

4. Output of "sh ip route" on West Router

<img width="563" height="282" alt="{C8C0A139-9D6D-40C1-864E-80372CE8E302}" src="https://github.com/user-attachments/assets/19518d2e-843b-428b-9152-4f4b841858d6" />

