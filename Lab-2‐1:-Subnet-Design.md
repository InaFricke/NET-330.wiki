# Lab 2-1: Subnet Design

### Subnet Design

Start with the biggest networks (bottom to top)

| VLAN | VLAN_NAME | Hosts Needed | Network | Netmask | Router Address |
|------|-----------|--------------|---------|---------|----------------|
| 1 | Management | 250 | 10.29.1.0/24 | 255.255.255.0 | 10.29.1.1 |
| 100 | FacStaff | 200 | 10.29.2.0/24 | 255.255.255.0 | 10.29.2.1 |
| 110 | Student | 450 | 10.29.3.0/23 | 255.255.254.0 | 10.29.3.1 |
| 130 | StuLab1 | 35 | 10.29.5.0/26 | 255.255.255.192 | 10.29.5.1 |
| 140 | StuLab2 | 35 | 10.29.5.64/26 | 255.255.255.192 | 10.29.5.65 |
| 200 | StuWireless | 900 | 10.29.6.0/22 | 255.255.252.0 | 10.29.6.1 |
| 210 | FSWireless | 650 | 10.29.10.0/22 | 255.255.252.0 | 10.29.10.1 |

### Start Building Network in Packet Tracer


