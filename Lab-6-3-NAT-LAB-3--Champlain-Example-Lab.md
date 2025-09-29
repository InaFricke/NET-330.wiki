# Lab 6-3 NAT LAB 3- Champlain Example Lab

notes: turn on routers they are in no shutdown mode


***
## Lab Topography

<img width="1078" height="704" alt="{62672440-2436-4C31-8BCF-BF3F4F774970}" src="https://github.com/user-attachments/assets/1da77a91-9598-4df3-9fd9-507bb030958e" />

***

### IP addressing

SUBNET Info:
```sh 

| Device | Subnet | IP Address | Default Gateway | Subnet Mask |
|--------|--------|------------|-----------------|-------------|
| Server-PT (Burlington Telecom Server) | 153.104.18.0/24 (BT Server Net) | 153.104.18.2 | 153.104.18.1 | 255.255.255.0 |
| Server-PT (Internal SRV) | 192.168.7.0/24 (IDC) | 192.168.7.2 | 192.168.7.1 | 255.255.255.0 |
| Server-PT (Pub Web SRV) | 192.168.7.0/24 (IDC) | 192.168.7.3 | 192.168.7.1 | 255.255.255.0 |
| PC-PT (Foster PC1) | 192.168.3.0/24 (Foster) | 192.168.3.2 | 192.168.3.1 | 255.255.255.0 |
| PC-PT (Foster PC2) | 192.168.3.0/24 (Foster) | 192.168.3.3 | 192.168.3.1 | 255.255.255.0 |
| PC-PT (Skiff PC1) | 192.168.1.0/24 (Skiff) | 192.168.1.2 | 192.168.1.1 | 255.255.255.0 |
| PC-PT (Skiff PC2) | 192.168.1.0/24 (Skiff) | 192.168.1.3 | 192.168.1.1 | 255.255.255.0 |


```