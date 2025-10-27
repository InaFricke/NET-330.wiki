### Configuring OSPF in Packet Tracer

| Network Name | Network Address | Subnet Mask | Default Gateway | Router acting as Gateway |
|---|---|---|---|---|
| Border-to-Data Center | 10.29.1.0 | 255.255.255.248 | 10.29.1.1 | Border |
| East-Router2 to Data Center | 10.29.1.20 | 255.255.255.252 | 10.29.1.21 | East-Router |
| DataCenter-to WestRouter4 | 10.29.1.32 | 255.255.255.252 | 10.29.1.33 | Data Center-Router |
| East | 10.29.20.0 | 255.255.255.0 | 10.29.20.1 | East-Router |
| West | 10.29.40.0 | 255.255.255.0 | 10.29.40.1 | West-Router |


***
West PC: 
IP: 10.29.40.5
Default GW: 10.29.40.1/24

East PC: 
IP: 10.29.20.5
Default GW: 10.29.20.1/24


***


1. Use IP info above to configure the network (this means assigning IP addresses to the appropriate router interfaces)

NOTE/Tips: The router-to-router subnets only have two addresses (/30) - the "router acting as gateway" gets the first useable address - and the other router on that network gets the next (only other) useable address.  

2. Add your name as part of the hostname on each router (e.g. hostname Adam-EastRouter2)

This is required to demonstrate it is your own PT file in the screenshots



4. Configure OSPF on all the routers: 

Create OSPF instance (router ospf instance_number)  [1 is fine]
Tell it to advertise on Area 0 all its (the router you are on) directly connected networks 
#(config-router) network network_address wildcard_mask area 0
5. Goal is to have East PC Ping West PC 

