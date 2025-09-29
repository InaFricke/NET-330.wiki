# Lab 6-1 NAT Configuration Static NAT


Web servers private IP: 10.0.0.2

Our goal is to "masquerade" the source IP so we want to use  a static "mapping" of 50.0.0.1 as the public IP address for this server.

Our task is to configure NAT on Router 1 to translate  to the web server's local IP of 10.0.0.2  to a public address of  50.0.0.1.


***

#### Network Diagram: We want 10.0.0.2 to be accessible as 50.0.0.1 from 30.0.0.2 

<img width="467" height="256" alt="{920EE0AF-0E8C-4446-8C9E-8C8BEA855E18}" src="https://github.com/user-attachments/assets/cca69c0f-38da-4bcb-b19d-c1de63fa3108" />

***

### R1

```sh
Router>enable
Router#configure terminal
Router(config)#hostname R1
R1(config)#interface fastethernet 0/0
R1(config-if)#ip address 10.0.0.1 255.0.0.0
R1(config-if)#no shutdown
R1(config-if)#exit
R1(config)#interface serial 0/0/0
R1(config-if)#ip address 20.0.0.2 255.0.0.0
R1(config-if)#no shutdown
R1(config-if)#exit
```
### R2


```sh
Router>enable
Router#configure terminal
Router(config)#hostname R0
R0(config)#interface fastethernet 0/0
R0(config-if)#ip address 30.0.0.1 255.0.0.0
R0(config-if)#no shutdown
R0(config-if)#exit
R0(config)#interface serial 0/0/0
R0(config-if)#ip address 20.0.0.1 255.0.0.0
R0(config-if)#clock rate 64000
R0(config-if)#bandwidth 64
R0(config-if)#no shutdown
R0(config-if)#exit
```

### Configure routing

#### R1

` ip route 30.0.0.0 255.0.0.0 20.0.0.1`

#### R0

` ip route 50.0.0.0 255.0.0.0 20.0.0.2 `

<img width="452" height="387" alt="{04200F28-67DC-469E-A2FC-C70D15AB03AD}" src="https://github.com/user-attachments/assets/451fcc58-c392-4069-a4ed-fe29c2884b6d" />

Test ping connectivity: From the PC's, test connectivity by pinging the router address of 20.0.0.1 and 30.0.0.1 (Ping to 10.0.0.2 should fail)


### Configure Static NAT on Router 1

1. Define "Inside" and "Outside" on your NAT interfaces:

```sh
R1(config)#interface fastEthernet 0/0
R1(config-if)#ip nat inside
R1(config-if)#exit
R1(config)#interface serial 0/0/0
R1(config-if)#ip nat outside
R1(config-if)#exit
```
2. Create the static rule

``` R1(config)#ip nat inside source static 10.0.0.2 50.0.0.1 ```

You should now be able to ping the web server using it's NAT address of 50.0.0.1

# Submit Screenshot of the PC successfully viewing the page at 50.0.0.1

<img width="713" height="293" alt="{8E0A7445-23E3-4565-90E0-C2539DFC2911}" src="https://github.com/user-attachments/assets/67a7cbcc-d76b-4bfb-8d33-fdc2de0b69c7" />

