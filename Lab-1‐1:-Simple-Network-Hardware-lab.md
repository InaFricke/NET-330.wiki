# Lab 1-1: Simple Network Hardware lab

Network Topology

Foster Subnet: `192.168.3.0/24`

Skiff Subnet: `192.168.1.0/24`

**Router Interface Configuration (CLI)**

   - Configure appropriate IP addresses on the router's FastEthernet interfaces
   - Ensure each interface is on the correct subnet

``` 
   Router> enable
   Router# configure terminal
   Router(config)# interface fastethernet0/0
   Router(config-if)# ip address 192.168.3.1 255.255.255.0
   Router(config-if)# no shutdown
   Router(config-if)# exit
   Router(config)# interface fastethernet0/1
   Router(config-if)# ip address 192.168.1.1 255.255.255.0
   Router(config-if)# no shutdown
   Router(config-if)# exit
   Router(config)# exit

```

### ?
confirm

write memory

show ip interface brief

  
**End Device Configuration**

 - Configure appropriate IP addresses on:
 - Laptop 

```  
IP Address: 192.168.3.2
Subnet Mask: 255.255.255.0
Default Gateway: 192.168.3.1
```
     - Server 
```  
IP Address: 192.168.1.2
Subnet Mask: 255.255.255.0
Default Gateway: 192.168.1.1
```

# Ping server from laptop

<img width="443" height="204" alt="{FC603B73-5BA4-4C01-8271-CD447EF2CF5C}" src="https://github.com/user-attachments/assets/7d6e9436-ffd6-4494-a888-944f3e91ca19" />


## Steps

Make sure the router configuration is clear.

1. Use ethernet cables to connect gear


2. Console into the 1841 using a USB console cable and Putty:Plug serial console cable (light blue) into USB port on Workstation. 

3. Open Device Manager to see what COM port it is using: 

`device manager > view > show hidden devices`

<img width="797" height="585" alt="{BE6CFFF7-D914-44F4-868C-BAAA996080D2}" src="https://github.com/user-attachments/assets/79f08ee5-48ac-4406-9deb-07d8ebaafee6" />


Connect cable to console port (also light blue) on router

Power on switch (plug it in if not already running)
Open Putty on Workstation
Under Connection - Go to Serial and enter the following

Serial Line to Connect: COM port from Step 2
Bits per sec    :  9600 
Data bits       :     8 
Parity          :  none 
Stop bits       :     1 
Flow control    :  none
Under Session - Select Serial and change the COM port to the # from Step 2:
Click Open - Hit Enter and you should have access!

3. Subnet for Foster is 192.168.3.0/24 

Subnet for Skiff is 192.168.1.0/24

4. Configure appropriate IP's on the router FastEthernet Interfaces

5  Configure appropriate IP's on the Laptop and server (Use Bootable Kali - see below)*

6. Ping server from laptop

### Booting Classroom NUCS to Kali Linux

Plug the USB Thumbdrive into the powered off workstation

Hit the F10 key during the NUC Splash Screen

From the Boot Menu – Select UEFI Vendor Product Code 2

Select “Live System (amd64)” (first option) from the menu
That will take you into a Live Kali Linux desktop

If needed:

Username: kali

Password: kali


SCREENSHOT OF PING:
<img width="1656" height="1290" alt="image" src="https://github.com/user-attachments/assets/f30bdee5-b11b-46b3-95fe-37d38db2eff2" />