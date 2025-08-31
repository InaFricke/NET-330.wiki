# Lab 1-3: Packet Tracer Review-Class Lab

This lab covers basic network configuration using Cisco Packet Tracer, including subnet configuration, device connectivity, traffic analysis, and configuration persistence.

### Network Topology

Foster Subnet: `192.168.3.0/24`

Skiff Subnet: `192.168.1.0/24`

Equipment: Laptop, Server, Switches, Router

**Cable Connections**

Use **Straight Through** 

     - Laptop → Switch
     - Server → Switch  
     - Switch → Router (FastEthernet ports)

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

## Submit: screenshot of a successful ping

<img width="1360" height="1522" alt="image" src="https://github.com/user-attachments/assets/d483677f-e429-4c5d-8f49-2315db6a3cfc" />

### Traffic Analysis in Packet Tracer

1. Go into "Simulation Mode" in Packet Tracer (stopwatch on lower right)

2. From Laptop - open up "web Browser" on Laptop Desktop

3. Enter the IP address of server and hit "go"

<img width="1678" height="754" alt="image" src="https://github.com/user-attachments/assets/0ee2b07f-53dd-46cf-8257-92bb55b2b308" />

4. Use Capture/Forward to send to packets hop-by-hop

5. Complete the TCP Handshake and the HTTP Request

6. Review Packet Details under the Simulation Panel


## Submit: Screenshot of Details of a HTTP packet

<img width="993" height="631" alt="image" src="https://github.com/user-attachments/assets/9a93f0d3-818f-439b-bdc1-081681b33174" />

### Practice Saving Router config

1. Go back to Real-Time mode (clock)

2. From Router: Config Tab: Save NVRAM

3. Power Off Router- use power button on physical tab

4. Power back on

5. Use Fast Forward button to get links back

6. Check router config to make sure Interface IP's are still there

<img width="1410" height="746" alt="image" src="https://github.com/user-attachments/assets/99168ea3-2d1c-4373-9c16-260cab808a34" />

