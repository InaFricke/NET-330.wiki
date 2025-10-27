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

5. Goal is to have East PC Ping West PC 

