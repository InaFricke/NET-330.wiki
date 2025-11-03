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

### Step I: Configure the Champlain College Router

`ena`

`configure terminal`

1. `ipv6 general-prefix champ 2620:E4:C000::/64`

1.5 `interface fa0/1`

2. `ipv6 address 2620:E4:C000::1/64`

3. `no shutdown`

4. `ipv6 unicast-routing`

Enable IPv6 local routing, Cisco will not route IPv6 between directly connected interfaces by default - like it does with IPv4

### Step II: config Champlain Host using SLAAC

SLAAC is a service that host can use to auto-assign an IP address based on the local routers prefix and the hosts MAC address

On Champlain Host- Desktop-IP configuration: Click Auto-Config under IPv6 Configration
You should see the IP address populate starting with 2620:e4:c000

<img width="677" height="166" alt="{416AAA22-3730-4BC5-8F80-8B7BECCE5421}" src="https://github.com/user-attachments/assets/5e0db556-16a1-430a-b71c-a93bb2cf9c52" />

From the Desktop Command Prompt: ping 2620:e4:c000::1 and it should succeed.

<img width="432" height="196" alt="{1BAF6FE7-690B-4B64-A778-0ECD6E431412}" src="https://github.com/user-attachments/assets/8bdbfc83-257d-42a3-90fa-5fb20ef8f8af" />

### Step III: Repeat Steps I and II for Middlebury

Perform the same steps for Middlebury but make sure to update the IPv6 networks/prefixes for Middlebury

`ipv6 general-prefix mid 2001:1890:139D::/64`

`ipv6 address 2001:1890:139D::1/64 `

<img width="665" height="160" alt="{A4123163-18AF-4514-8BA8-6EBF3DCB0B33}" src="https://github.com/user-attachments/assets/0f8bafa8-aff9-46ff-a2c1-689889aac692" />

<img width="412" height="194" alt="{5C155390-0615-4951-ABB3-F421A2097DC6}" src="https://github.com/user-attachments/assets/c81da06d-ffa5-4b30-8d86-002052adb33a" />

### Step IV: Configure VTEL Router

Enable ipv6 unicast-routing as you did with Champlain and Middlebury
Assign an IP address to F0/0 using the "eui" shortcut.  This essentially sets the prefix and then uses that MAC address for the host portion.  This is similar to auto-config but is used on the router itself
e.g. On interface FastEthernet 0/0: ipv6 address x.x.x.x::/64 eui-64  where x's are the VTEL prefix
Make sure interface is not shutdown
Exit config mode and run "show ipv6 interface brief" to see that an IPv6 address is assigned

```sh
ena
conf t
ipv6 unicast-routing
interface fa0/0
ipv6 address 1800:2200:185::/64 eui-64
exit
exit
show ipv6 interface brief
```
<img width="416" height="116" alt="{DCA84BAB-79D8-40F6-9A11-29BE02CC6295}" src="https://github.com/user-attachments/assets/c6f1bf90-a6d9-49e5-a132-d5428cf26740" />

### Step V: Configure Middlebury and Champlain router ISP interfaces to get IPv6 addresses

On both routers, for FastEthernet 0/0, set the ipv6 address to autoconfigure:
```sh
ena
conf t
interface fa0/0
ipv6 address autoconfig
no shutdown
```
Test:
Use show `ipv6 interface brief` to make sure they have addresses on the VTEL network
Ping among the router VTEL addresses to ensure connectivity

<img width="419" height="119" alt="{0EE28A4B-C758-4097-8FCA-639127F00C9D}" src="https://github.com/user-attachments/assets/cce383c9-25d0-4c83-a4b3-31f2fdc1253c" />

### Step VI: Configure IPv6 RIP so that the Routes are Broadcast

1. On all 3 routers - and each interface using IPv6 - enable RIP with a process number.

`ipv6 rip process6 enable` (6 can be any number)

Exit config mode: run the show ipv6 route command and you should see all of the networks on each of the routers
You should now be able to ping Champlain Host to Middlebury Host!

<img width="556" height="206" alt="{E65B0880-32AE-4F99-94A0-F1929AED42D4}" src="https://github.com/user-attachments/assets/04c73ea6-d578-43c8-9547-2989c000ffc0" />



