# Homework Lab 11-1 Cisco Access-List Assignment

Configuration:
The initial configuration of all routers, switches, and end devices has been completed. In addition, the router labeled ISP has been configured as a route generator to simulate the internet.

Initial Conectivity Test:
Prior to continuing to the next page, Use Ping to test and insure that the initial network has complete connectivity. Check connectivity between PC's and Mail / File servers

<img width="777" height="549" alt="image" src="https://github.com/user-attachments/assets/cff55466-1dad-4bc4-8bb9-65e8ed812a19" />


***

## Configuring a Standard ACL
Standard ACLs can filter traffic based on source IP address only. A typical best practice is to configure a standard ACL as close to the destination as possible.

 In this task, you are configuring a standard ACL. The ACL is designed to block traffic from the 192.168.11.0/24 network from accessing any local networks on R3. This ACL will be applied inbound on the R3 serial interface. Remember that every ACL has an implicit “deny all” that causes all traffic that has not matched a statement in the ACL to be blocked. For this reason, add the permit any statement to the end of the ACL.

1. Create a standard named ACL
```sh
R3> enable
R3# configure terminal
R3(config)# ip access-list standard STND-1
R3(config-std-nacl)# deny 192.168.11.0 0.0.0.255
R3(config-std-nacl)# permit any
R3(config-std-nacl)# exit
```

2. Apply to the interface

```sh
R3(config)# interface serial 0/0/0
R3(config-if)# ip access-group STND-1 in
R3(config-if)# exit
R3(config)# exit
```

3. Check

```sh
R3# show ip access-lists
R3# show ip interface serial 0/0/0
```

<img width="268" height="391" alt="image" src="https://github.com/user-attachments/assets/99533efd-2744-4214-9571-5be2816bc1c7" />

On PC3 ping 192.168.30.10 Expected Result: Ping should FAIL - PC3 is blocked because its source IP (192.168.11.10) is within the denied 192.168.11.0/24 network.

On routers 1,2, and 3

```sh
write memory
```
***

## Configuring an Extended ACL
When greater granularity is required, you should use an extended ACL. Extended ACLs can filter traffic based on more than just source address. Extended ACLs can filter on protocol, source, and destination IP addresses, and source and destination port numbers.

An additional policy for this network states that devices from the 192.168.10.0/24 LAN are only permitted to reach internal networks. Computers on this LAN are not permitted to access the Internet. Therefore, these users must be blocked from reaching the IP address 200.200.200.1. Because this requirement needs to enforce both source and destination, an extended ACL is needed.

1. Create the extended ACL on R2
```sh
R2> enable
R2# configure terminal
R2(config)# ip access-list extended EXTEND-1
R2(config-ext-nacl)# deny ip 192.168.10.0 0.0.0.255 host 200.200.200.1
R2(config-ext-nacl)# permit ip any any
R2(config-ext-nacl)# exit
```

2. Apply ACL to the interface
```sh
R2(config)# interface serial 0/0/0
R2(config-if)# ip access-group EXTEND-1 out
R2(config-if)# exit
R2(config)# exit
```

3. Check
```sh
R2# show ip access-lists EXTEND-1
R2# show ip interface serial 0/0/0
```

Test 1: From PC-1 ping 200.200.200.1. Expected Result: Ping should FAIL - PC-1 (192.168.10.0/24 network) is blocked from reaching 200.200.200.1.
```sh
PC-1> ping 200.200.200.1
```

Test 2: From PC-1 ping 192.168.30.10 (PC-5). Ping should SUCCEED - PC-1 can reach other internal networks.
```sh
PC-1> ping 192.168.30.10
```

On routers 1, 2, and 3
```sh
write memory
```


***

# Bonus Task's 2 and 3

### Option 2-3 Mail and Web server

```sh

R1> enable
R1# configure terminal
R1(config)# ip access-list extended BONUS-TASKS
R1(config-ext-nacl)# permit tcp any host 192.168.20.200 eq 25
R1(config-ext-nacl)# deny ip any host 192.168.20.200
R1(config-ext-nacl)# permit tcp any host 192.168.20.201 eq 80
R1(config-ext-nacl)# deny ip any host 192.168.20.201
R1(config-ext-nacl)# permit ip any any
R1(config-ext-nacl)# exit

R1(config)# interface fastEthernet 0/0
R1(config-if)# ip access-group BONUS-TASKS in
R1(config-if)# exit
R1(config)# exit
R1# write memory

```

Ping to 192.168.20.200 worked it should have failed. 

```sh
R1# show ip access-lists
R1# show running-config | section interface FastEthernet0/0
```

<img width="285" height="442" alt="image" src="https://github.com/user-attachments/assets/d20f1cb1-2d9b-4cdc-aa15-daab40fb1f42" />

ACL needs to be applyed to outdbound 

```sh
R1# configure terminal
R1(config)# interface fastEthernet 0/0
R1(config-if)# no ip access-group BONUS-TASKS in
R1(config-if)# ip access-group BONUS-TASKS out
R1(config-if)# exit
R1(config)# exit
R1# write memory
```

