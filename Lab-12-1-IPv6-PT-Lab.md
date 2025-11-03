#Lab 12-1 IPv6 PT Lab

<img width="900" height="364" alt="{B43E2F06-07DE-425A-9925-92260DAAE1B7}" src="https://github.com/user-attachments/assets/43c6c925-a51b-4999-bdca-97d45f961dc1" />

Goal: Successfully ping between an IPv6 host at Champlain and an IPv6 Host at Middlebury

Guidelines:

2620:E4:C000::/64 assigned prefix to Champlain College
2001:1890:139D::/64 assigned prefix to Middlebury College
1800:2200:185::/64 is the network used by the ISP, VTEL, to connect Champlain and Middlebury.

Helpfull Notes:
```sh
Define the general prefix:
Use the command ipv6 general-prefix prefix-name ipv6-prefix/prefix-length.
Replace prefix-name with a descriptive name for your prefix (e.g., my-prefix).
Replace ipv6-prefix/prefix-length with the desired IPv6 prefix and its length (e.g., 2001:DB8:2222::/48).
Example: ipv6 general-prefix my-prefix 2001:DB8:2222::/48
```
***

Step I: Configure the Champlain College Router

`ena`

`configure terminal`

1. `ipv6 general-prefix champ 2620:E4:C000::/64`

2. `ipv6 address champ ::1/64`

3. `no shutdown`

4. `ipv6 unicast-routing`

Enable IPv6 local routing, Cisco will not route IPv6 between directly connected interfaces by default - like it does with IPv4

### Step II: config Champlain Host using SLAAC

SLAAC is a service that host can use to auto-assign an IP address based on the local routers prefix and the hosts MAC address

On Champlain Host- Desktop-IP configuration: Click Auto-Config under IPv6 Configration
You should see the IP address populate starting with 2620:e4:c000

<img width="677" height="166" alt="{416AAA22-3730-4BC5-8F80-8B7BECCE5421}" src="https://github.com/user-attachments/assets/5e0db556-16a1-430a-b71c-a93bb2cf9c52" />

From the Desktop Command Prompt: ping 2620:e4:c000::1 and it should succeed.
