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
On PC3 ping 192.168.30.10 Expected Result: ❌ Ping should FAIL - PC3 is blocked because its source IP (192.168.11.10) is within the denied 192.168.11.0/24 network.

On routers 1,2, and 3

```sh
write memory
```
***