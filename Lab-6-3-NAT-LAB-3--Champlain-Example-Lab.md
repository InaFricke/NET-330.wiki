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

Remember: make sure to use an IP from the Champlain Public Network as the PAT pool address
Use Lab 6-2 as a reference for the configuration