# Lab 3-2 - Lab Prep

Use Lab 2-1.pkt working file.


1. Using the "End Devices" objects, drag a Generic Server (3rd from left) to the left of the East Core Switch

2. Give your server an IP address from your Mgmt VLAN subnet (I recommend 10.x.y.2) and set the Gateway to 10.x.y.1

IP: 10.29.10.2 /24
Gateway: 10.29.10.1 

3.  Configure East-Core-Switch Fast Ethernet port 0/3 as an access port on VLAN 1

`switchport mode access`

`switchport access vlan 1`

<img width="695" height="341" alt="image" src="https://github.com/user-attachments/assets/df8fdca7-98f6-45e5-805c-70cd602c1206" />

4. Assign an ip address from your Mgmt VLAN Subnet to East Core Switch

```
East-Core-Switch> enable
East-Core-Switch# configure terminal
East-Core-Switch(config)# interface vlan 1
East-Core-Switch(config-if)# ip address 10.x.y.1 255.255.255.0
East-Core-Switch(config-if)# no shutdown
```

5. Connect your server (F0) to East Core on F0/3

6. Check connectivity

<img width="1688" height="1176" alt="image" src="https://github.com/user-attachments/assets/53136379-3ad4-49e7-bcb7-53cd67588f1f" />





