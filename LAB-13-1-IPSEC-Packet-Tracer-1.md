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
``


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

</body></html><!--EndFragment-->
</body>
</html>

DO NOT MOVE ON TILL: Public IP's can ping Private IP's can not
