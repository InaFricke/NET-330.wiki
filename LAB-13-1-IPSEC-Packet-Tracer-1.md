### Environmental Impact of Data Storage


## Configure interfaces

1. Assign appropriate IP addresses to all router interfaces and the servers
make 

```sh
vtel-router(config)#interface fa0/0
vtel-router(config-if)#ip address 216.93.144.1 255.255.255.0
vtel-router(config-if)#no shutdown
```
on Middle:

```sh
mid-router(config)#ip route 0.0.0.0 0.0.0.0 
mid-router(config)#ip route 0.0.0.0 0.0.0.0 140.230.18.1
```
on champ:

```sh
champ-router(config)#ip route 0.0.0.0 0.0.0.0 216.93.144.1
champ-router(config)#exit
```

Device | Interface | Location | IP Address | Subnet Mask
-- | -- | -- | -- | --
Champlain Router | fa0/0  | Public side | 216.93.144.2 | 255.255.255.0
Champlain Router | fa0/0  | Private side | 172.16.84.1 | 255.255.255.0
Champlain Server |  fa0 | Private network | 172.16.84.100 | 255.255.255.0
Middlebury Router | fa0/1  | Public side | 140.230.18.2 | 255.255.255.0
Middlebury Router |  fa0/0 | Private side | 192.168.25.1 | 255.255.255.0
Middlebury Server |  fa0/1 | Private network | 192.168.25.50 | 255.255.255.0
V Champ | fa0/0  | Public side | 216.93.144.1 | 255.255.255.0
V Mid | fa0/1  | Public side | 140.230.18.1 | 255.255.255.0

DO NOT MOVE ON TILL: Public IP's can ping Private IP's can not

***

### Configure Champlain Router

#### 1. Identify traffic to send through tunnel with access-list

- source network is Champlain Private

- destination network is Middlebury Private

- number can be any number above 100- used to identify the list when you assign to a VPN tunnel (101)

`access-list 101 permit ip 172.16.84.0 0.0.0.255 192.168.25.0 0.0.0.255`

#### 2. Configure IKE Phase 1 ISAKMP Policy on Champlain Router

Remember - ipsec site-to-site VPN's require parameters for 2 tunnels.  This first one is to set up for a secure key exchange - so that session keys can be securely set-up for the bulk data transfer in the second tunnel.

You will configure the crypto ISAKMP policy idenitified with the number "10" and the shared authentication key "NET330" . You will configure the encryption method, key exchange method, and DH method. Note: The highest DH group currently supported by Packet Tracer is group 5. In a production network, you would configure at least DH 14.

```sh
champ-router(config)# crypto isakmp policy 10
champ-router(config-isakmp)# encryption aes 256
champ-router(config-isakmp)# authentication pre-share
champ-router(config-isakmp)# group 5
champ-router(config-isakmp)# exit
champ-router(config)# crypto isakmp key NET330 address 140.230.18.2
```

####3. Configure the IKE Phase 2 IPsec policy

This sets the parameters for the internal tunnel - the one that will transfer data between the two sites

a. Create the transform-set "VPN-SET" to use esp-aes and esp-sha-hmac as your cryptographic settings:

`crypto ipsec transform-set VPN-SET esp-aes esp-sha-hmac`

b. Create the crypto map:
```sh
champ-router(config)# crypto map VPN-MAP 10 ipsec-isakmp
champ-router(config-crypto-map)# description VPN connection to Middlebury
champ-router(config-crypto-map)# set peer 140.230.18.2
champ-router(config-crypto-map)# set transform-set VPN-SET
champ-router(config-crypto-map)# match address 101
champ-router(config-crypto-map)# exit
```
#### 4.  Configure the "crypto map" on the outgoing interface.

You can bind the "VPN-MAP" crypto map you created  to the outgoing  interface (likely FastEthernet 0/0 in our lab)

```sh
R1(config)# interface FastEthernet 0/0
R1(config-if)# crypto map VPN-MAP
```
The Champlain side of the site-to-site VPN should be done now.


### Configure Middleburry Router

```sh
access-list 101 permit ip 192.168.25.0 0.0.0.255 172.16.84.0 0.0.0.255

mid-router(config)# crypto isakmp policy 10
mid-router(config-isakmp)# encryption aes 256
mid-router(config-isakmp)# authentication pre-share
mid-router(config-isakmp)# group 5
mid-router(config-isakmp)# exit
mid-router(config)# crypto isakmp key NET330 address 216.93.144.2

crypto ipsec transform-set VPN-SET esp-aes esp-sha-hmac

mid-router(config-crypto-map)# exit
mid-router(config)# crypto ipsec transform-set VPN-SET esp-aes esp-sha-hmac
mid-router(config)# crypto map VPN-MAP 10 ipsec-isakmp
mid-router(config-crypto-map)# description VPN connection to Champlain
mid-router(config-crypto-map)# set peer 216.93.144.2
mid-router(config-crypto-map)# set transform-set VPN-SET
mid-router(config-crypto-map)# match address 101
mid-router(config-crypto-map)# exit

mid-router(config)# interface FastEthernet 0/0
mid-router(config-if)# crypto map VPN-MAP
```
<img width="562" height="690" alt="{2AA63208-5AE3-43BE-AD52-FEA19D0F0487}" src="https://github.com/user-attachments/assets/5847526b-c812-4f4c-a242-1b24627962dc" />
<img width="549" height="687" alt="{FC5C586D-B7F4-427F-945D-555DF8210C18}" src="https://github.com/user-attachments/assets/6de9e95b-cbc6-4c02-bc1d-774c49c7d6ca" />
