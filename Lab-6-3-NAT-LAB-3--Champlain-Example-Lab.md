# Lab 6-3 NAT LAB 3- Champlain Example Lab

notes: turn on routers they are in no shutdown mode


***
## Lab Topography

<img width="1078" height="704" alt="{62672440-2436-4C31-8BCF-BF3F4F774970}" src="https://github.com/user-attachments/assets/1da77a91-9598-4df3-9fd9-507bb030958e" />

***

### IP addressing

SUBNET Info:

| Device | Subnet | IP Address | Default Gateway | Subnet Mask |
|--------|--------|------------|-----------------|-------------|
| Server-PT (Burlington Telecom Server) | 153.104.18.0/24 (BT Server Net) | 153.104.18.2 | 153.104.18.1 | 255.255.255.0 |
| Server-PT (Internal SRV) | 192.168.7.0/24 (IDC) | 192.168.7.11 | 192.168.7.1 | 255.255.255.0 |
| Server-PT (Pub Web SRV) | 192.168.7.0/24 (IDC) | 192.168.7.12 | 192.168.7.1 | 255.255.255.0 |
| PC-PT (Foster PC1) | 192.168.3.0/24 (Foster) | 192.168.3.11 | 192.168.3.1 | 255.255.255.0 |
| PC-PT (Foster PC2) | 192.168.3.0/24 (Foster) | 192.168.3.12 | 192.168.3.1 | 255.255.255.0 |
| PC-PT (Skiff PC1) | 192.168.1.0/24 (Skiff) | 192.168.1.11 | 192.168.1.1 | 255.255.255.0 |
| PC-PT (Skiff PC2) | 192.168.1.0/24 (Skiff) | 192.168.1.12 | 192.168.1.1 | 255.255.255.0 |

### Configure PAT on CC Border Router so that Foster and Skiff PC's can ping the BT server.

Remember: Foster and Skiff are using private IP addresses (192.168....) - so they can use a shared public IP to access Internet services (such as the Burlington Telecom Server)
Must demonstrate that NAT is working by showing ip nat translation table.  You will need to ping the server from CC pc's to generate entries in the table

Hint: access lists can have more than one network in them - just enter a "access-list 1 permit..." line for each network that is allowed (Skiff and Foster)

***

On CC Border Router

```sh 
FastEthernet0/0: 192.168.100.1 (Inside - connects to CC Core Switch/CC Backbone)
FastEthernet0/1: 219.93.144.1 (Outside - connects toward BT Router)
```

1. Define inside and outside interfaces

```sh
CC-Border# configure terminal
CC-Border(config)# interface FastEthernet0/0
CC-Border(config-if)# ip nat inside
CC-Border(config-if)# exit

CC-Border(config)# interface FastEthernet0/1
CC-Border(config-if)# ip nat outside
CC-Border(config-if)# exit
```

2. Create the addresspool

`ip nat pool CCPAT 219.93.144.2 219.93.144.2 netmask 255.255.255.0`

3. Create Access-List

```sh
access-list 1 permit 192.168.3.0 0.0.0.255
access-list 1 permit 192.168.1.0 0.0.0.255
```

4. Enable overload

`ip nat inside source list 1 pool CCPAT overload`

5. `exit` and `write memory`

### Confirrm

1. ping 153.104.18.2 from foster and skiff

2. `show ip nat translations`
<img width="394" height="90" alt="image" src="https://github.com/user-attachments/assets/62368b7a-7814-4461-a0c0-b3aae2a4d179" />


***

### Configure Static NAT on Border Router so that BT Server can access the Ireland Pub Web Server

Map the Pub Web Server's private IP (192.168.7.12) to a public IP from 219.93.144.0/24.
Choose an available public IP:

219.93.144.1 = CC Border Router (already used)
219.93.144.2 = PAT Pool (already used)
219.93.144.3 = Available! 

1. Create the Static NAT Rule

`ip nat inside source static 192.168.7.12 219.93.144.3`

`write memory`

2. `show ip nat translations`

<img width="379" height="37" alt="image" src="https://github.com/user-attachments/assets/798d574f-4f57-47d9-82a0-1425b6d11a40" />

### Confirm

1. on BTS ping 219.93.144.3

<img width="292" height="146" alt="image" src="https://github.com/user-attachments/assets/4dba3ead-8fea-409b-b8db-bce63e014c52" />

2. Open the web browser on BTS and try to get to the Ireland Pub Web Server 
 
<img width="717" height="470" alt="image" src="https://github.com/user-attachments/assets/e5fee320-34ab-448e-8617-782301601405" />

