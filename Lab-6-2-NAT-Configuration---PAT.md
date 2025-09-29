# Lab 6-2 NAT Configuration - PAT

NAT Configuration - PAT (Port Address Translation):

In Dynamic Nat, translations are made IP to IP. So you need as many global IP address as you have inside local address. That's an issue if you have few global IP address and hundreds of inside local address to translate. In such situations, you need to use PAT.

The private address PC's (on the 192.168.0.0/24 network) will all use 30.0.0.120 as their (shared) Public IP address

Our internal network is using the 192.168.0.0 network and we have one public ip addresses to use- 30.0.0.120

***

## Lab Topology

<img width="479" height="330" alt="{08530B23-FB38-45C1-8825-25F2C56507BA}" src="https://github.com/user-attachments/assets/5be57ac9-6f37-457f-9fef-34cb40480754" />


***

#### Configure Router Interfaces

On Router 1: FE 0/0 192.168.0.1/24 and Serial 0/0/0 30.0.0.1/8

```sh 
Router(config)#hostname R1
R1(config)#interface fastethernet 0/0
R1(config-if)#ip address 192.168.0.1 255.255.255.0
R1(config-if)#no shutdown
exit
R1(config)#interface serial 0/0/0
R1(config-if)#ip address 30.0.0.1 255.0.0.0
R1(config-if)#no shutdown
```
On Router 2: FE 0/0 20.0.0.1/8 and Serial 0/0/0 30.0.0.2/8

```sh
Router(config)#hostname R0
R0(config)#interface fastethernet 0/0
R0(config-if)#ip address 20.0.0.1 255.0.0.0
R0(config-if)#no shutdown
R0(config-if)#exit
R0(config)#interface serial 0/0/0
R0(config-if)#ip address 30.0.0.2 255.0.0.0
R0(config-if)#no shutdown
```
#### Configure Routing 

On Router 1: Set the Default Route (or Gateway of Last Resort) to Router 2

`R1(config)#ip route  0.0.0.0 0.0.0.0 30.0.0.2`

At this point, there should be no connectivity between the PC's and the external networks/server. Ping will fail to 20.0.0.2

<img width="415" height="181" alt="{15398D0B-0FDC-4363-AAC5-35281B65135E}" src="https://github.com/user-attachments/assets/6e7edb63-93b2-4e2a-817d-3b282cbf67d0" />

#### Configure PAT on Router 1

1. Define "Inside" and "Outside" interfaces

```sh
R1(config)#interface fastEthernet 0/0
R1(config-if)#ip nat inside
R1(config-if)#exit
R1(config)#interface serial 0/0/0
R1(config-if)#ip nat outside
R1(config-if)#exit
```