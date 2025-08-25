# Lab 1-1: Simple Network Hardware lab

1. Turn ports on 

2. 
Foster Network: 192.168.3.0/24
Skiff Network: 192.168.1.0/24

3. 
```
enable
configure terminal
interface fastethernet 0/0
 ip address 192.168.3.1 255.255.255.0
 no shutdown
exit
interface fastethernet 0/1
 ip address 192.168.1.1 255.255.255.0
 no shutdown
exit
end
write memory
```
confirm
`show ip interface brief`

# Ping server from laptop

<img width="443" height="204" alt="{FC603B73-5BA4-4C01-8271-CD447EF2CF5C}" src="https://github.com/user-attachments/assets/7d6e9436-ffd6-4494-a888-944f3e91ca19" />


cleared the router

<img width="777" height="580" alt="{67B7B755-E6E0-4F81-BAD2-E66A5AAB2854}" src="https://github.com/user-attachments/assets/561ca297-78b1-43da-bffc-7a459127ac4a" />


<img width="797" height="585" alt="{BE6CFFF7-D914-44F4-868C-BAAA996080D2}" src="https://github.com/user-attachments/assets/79f08ee5-48ac-4406-9deb-07d8ebaafee6" />

device manager > view > show hidden devices




``` Router(config-if)#interface fastethernet 0/0
Router(config-if)#ip address 192.168.3.1 255.255.255.0
Router(config-if)#no shutdown
Router(config-if)#exit
Router(config)#interface fastethernet 0/1
Router(config-if)#ip address 192.168.1.1 255.255.255.0
Router(config-if)#no shutdown
Router(config-if)#exit
Router(config)#exit
Router#
%SYS-5-CONFIG_I: Configured from console by console
copy running-config startup-config
Destination filename [startup-config]? 
Building configuration...
[OK]
```