### ISP

```sh
 enable
configure terminal
hostname ISP

interface GigabitEthernet0/0
 ip address 152.16.10.2 255.255.255.252
 no shutdown
 exit

interface GigabitEthernet0/1
 ip address 212.232.16.2 255.255.255.252
 no shutdown
 exit

interface GigabitEthernet0/2
 ip address 89.25.202.2 255.255.255.252
 no shutdown
 exit

end
write memory
```