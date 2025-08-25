# Lab 1-1: Simple Network Hardware lab

1. turn ports on in router

2. 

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
3. 
<img width="443" height="204" alt="{FC603B73-5BA4-4C01-8271-CD447EF2CF5C}" src="https://github.com/user-attachments/assets/7d6e9436-ffd6-4494-a888-944f3e91ca19" />

