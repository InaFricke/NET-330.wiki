# 9-2 Build a Network Challenge 2- BGP

OSPF (Open Shortest Path First):

Purpose: Routing INSIDE a single organization/company
Type: Interior Gateway Protocol (IGP)
Usage: Foster 202 Company's internal network
Speed: Fast convergence (5-10 seconds)
Trust: Routers share all routing info openly - they trust each other
Example: BTV-Router ↔ MTL-Router ↔ BTV-Dist-Switch

BGP (Border Gateway Protocol):

Purpose: Routing BETWEEN different organizations/companies
Type: Exterior Gateway Protocol (EGP)
Usage: Connecting Foster 202 to ISPs, Partners, Customers
Speed: Slow convergence (30-180 seconds) - stability over speed
Trust: Routers are careful about what routes they share - different owners
Example: Foster 202 (AS 3033) ↔ Vermont ISP (AS 1010) ↔ Pacific ISP (AS 2054)


***


### BVT router

```sh
enable
configure terminal

! Interface to Vermont ISP
interface FastEthernet0/1
 ip address 192.168.2.2 255.255.255.252
 duplex auto
 speed auto
 no shutdown
 exit

! Default route to Vermont ISP
ip route 0.0.0.0 0.0.0.0 192.168.2.1

! add existing OSPF configuration
router ospf 1
 default-information originate
 exit

! BGP Configuration
router bgp 3033
 bgp log-neighbor-changes
 no synchronization
 neighbor 192.168.2.1 remote-as 1010
 redistribute ospf 1
 exit

ip classless
exit
```

<img width="214" height="86" alt="image" src="https://github.com/user-attachments/assets/ccc7a7ad-0b35-4c81-8482-32fb3cfa36a8" />

### Vermont ISP

```sh

enable
configure terminal
hostname Vermont-ISP

! Interface to BTV-Router
interface FastEthernet0/1
 ip address 192.168.2.1 255.255.255.252
 duplex auto
 speed auto
 no shutdown
 exit

! Interface to Pacific-ISP
interface FastEthernet0/0
 ip address 192.168.1.1 255.255.255.252
 duplex auto
 speed auto
 no shutdown
 exit

! Configure BGP for AS 1010
router bgp 1010
 bgp log-neighbor-changes
 no synchronization
 ! Peer with BTV-Router (AS 3033)
 neighbor 192.168.2.2 remote-as 3033
 ! Peer with Pacific-ISP (AS 2054)
 neighbor 192.168.1.2 remote-as 2054
 ! Advertise Vermont ISP networks
 network 192.168.1.0 mask 255.255.255.252
 network 192.168.2.0 mask 255.255.255.252
 exit
exit

```

`show ip bgp summary`

<img width="403" height="173" alt="image" src="https://github.com/user-attachments/assets/eedef713-07df-4aa2-a111-b81f062f8d92" />

`show ip interface brief`

<img width="408" height="81" alt="image" src="https://github.com/user-attachments/assets/2a74500d-4b2b-4027-8d42-bd2cba42cd01" />

```sh 
enable
configure terminal
hostname Pacific-ISP

! Interface to Vermont-ISP
interface FastEthernet0/0
 ip address 192.168.1.2 255.255.255.252
 duplex auto
 speed auto
 no shutdown
 exit

! Interface to Partner-Co
interface FastEthernet0/1
 ip address 192.168.3.1 255.255.255.252
 duplex auto
 speed auto
 no shutdown
 exit

! Interface to Customer-Co
interface Serial0/1/0
 ip address 192.168.4.1 255.255.255.252
 clock rate 2000000
 no shutdown
 exit

! Configure BGP for AS 2054
router bgp 2054
 bgp log-neighbor-changes
 no synchronization

 ! Peer with Vermont-ISP (AS 1010)
 neighbor 192.168.1.1 remote-as 1010

 ! Peer with Customer-Co (AS 5132)
 neighbor 192.168.4.2 remote-as 5132

 ! Peer with Partner-Co (AS 34908)
 neighbor 192.168.3.2 remote-as 34908

 ! Advertise Pacific ISP networks
 network 192.168.1.0 mask 255.255.255.252
 network 192.168.4.0 mask 255.255.255.252
 network 192.168.3.0 mask 255.255.255.252
 exit
exit
```

### Partner CO

```sh
enable
configure terminal
hostname Partner-Co

! Interface to Pacific-ISP
interface FastEthernet0/1
 ip address 192.168.3.2 255.255.255.252
 duplex auto
 speed auto
 no shutdown
 exit

! Interface to Partner LAN/Switch
interface FastEthernet0/0
 ip address 10.15.6.1 255.255.255.0
 duplex auto
 speed auto
 no shutdown
 exit

! Configure BGP for AS 34908
router bgp 34908
 bgp log-neighbor-changes
 no synchronization
 ! Peer with Pacific-ISP (AS 2054)
 neighbor 192.168.3.1 remote-as 2054
 ! Advertise Partner networks
 network 10.15.6.0 mask 255.255.255.0
 network 192.168.3.0 mask 255.255.255.252
 exit
exit
```

### Customer

```sh

enable
configure terminal
hostname Customer-Co

! Interface to Customer Switch
interface Serial0/1/0
 ip address 10.200.24.1 255.255.255.0
 duplex auto
 speed auto
 no shutdown
 exit

! Interface to Pacific-ISP
interface Serial0/1/0
 ip address 192.168.4.2 255.255.255.252
 no shutdown
 exit

! Configure BGP for AS 5132
router bgp 5132
 bgp log-neighbor-changes
 no synchronization
 ! Peer with Pacific-ISP (AS 2054)
 neighbor 192.168.4.1 remote-as 2054
 ! Advertise Customer Co networks
 network 192.168.4.0 mask 255.255.255.252
 network 10.200.24.0 mask 255.255.255.0
 exit

exit
```
### Troubleshooting

<img width="1118" height="824" alt="image" src="https://github.com/user-attachments/assets/6140d8a7-80d3-41dd-98f4-84f81dfe9c10" />


```sh 

enable
configure terminal
interface FastEthernet0/0
 no shutdown
 exit
exit

enable
configure terminal
interface FastEthernet0/0
 ip address 10.200.24.1 255.255.255.0
 exit
exit

```
<img width="425" height="81" alt="image" src="https://github.com/user-attachments/assets/dabd99c9-0ec4-4317-a94e-f596d2855eb5" />


**Verification Commands:**

show ip bgp summary
show ip bgp
show ip route


***

<img width="539" height="251" alt="image" src="https://github.com/user-attachments/assets/c946e403-ddad-43fb-93cf-097840d09915" />

