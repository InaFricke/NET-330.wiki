## Lab Prep

For this lab, we will work in 4 groups - West, Central, Yonder, and East

Each group will need:
* 3 Cisco Switches (3750’s
* 3 Power Cables
* 1 Console Cable
* 4 Ethernet Cables
* 3 Workstations
* 1 to Console into switches and have Canvas/Lab materials
* 2 to boot to kali with USB tokens - they will be your Clinic and Admin PCs

<img width="659" height="472" alt="{71C3968E-A85C-49B8-A8B4-C44ED24FE55E}" src="https://github.com/user-attachments/assets/fff2a571-ae9d-493f-bd07-3618c6fea50c" />

<img width="577" height="403" alt="{60D1647A-D63A-4C7B-B775-2220B02A9348}" src="https://github.com/user-attachments/assets/0db56359-79c7-4ce0-9e5c-eaed0002362c" />

## Major Steps

1. Reset Startup to default (when you plug it in hold mode down for 16 seconds you should see switch somthing on putty

* From putty press ctrl-break while router stats booting

* at rommon prompt type `confreg 0x2142`

* at rommon prompt type `reset` to restart the router

* When the router offers to go through setup type no

* at Router> prompt type `enable` to enter the privileged enable mode.

* at Router# prompt type `copy running-config startup-config`

* at Router# prompt type `config t`

* at the config prompt type `config-register 0x2102`

* type `exit` to leave config mode

* type `write memory` to create a configuration

* type `reload` to reload


2. Configure your group’s MLS (MultiLayer Switch)

Set hostname to proper name: Central-MLS


## Central Clinic PC

1. Plug in USB

2. Poweroff

3. Press enter when it gets to the kali bootable

4. Advanced network configuration

5. Wired connection 1

6. Manual, IPv4 

`192.168.20.2` IP
`24` Netmask
`192.168.29.1` Gateway

7. `systemctl restart NetworkManager`

8. Ip addr


## Central Admin PC

1. Plug in USB

2. Poweroff

3. Press enter when it gets to the kali bootable

4. Advanced network configuration

5. Wired connection 1

6. Manual, IPv4 

`192.168.21.2` IP
`24` Netmask
`192.168.21.1` Gateway

7. `systemctl restart NetworkManager`

8. Ip addr


***

# Packet tracer 4-1

I used 3650 MLS for all of the switches as expected in the Hardware lab.
With the 3650 switches you do not need to use the “switchport trunk encapsulation dot1q”
command as you would on the 2960 switches.

### Central-MLS

1.

<img width="318" height="218" alt="image" src="https://github.com/user-attachments/assets/d5711bab-8206-40f1-8a1f-f4c897421522" />

2. Connect the MLS with North and South using a copper crossover cable. 

north: gig0/1 - gig0/1

south: gig0/2 - gig0/1

3. Switch from trunk to access

<img width="439" height="198" alt="image" src="https://github.com/user-attachments/assets/fdfb2ce6-104b-46a7-ae19-9f3406465f46" />

### North Central

1. Go through the CLI and on Gig0/2 set the access port to 200 (CentralClinic)

2. Follow step one below with North central as the Hostname

### South Central

1. 
``` sh
Switch(config-if)#hostname SoutCentralSwitch
SoutCentralSwitch(config)#vlan 200
SoutCentralSwitch(config-vlan)#nanname CentralClinic
SoutCentralSwitch(config-vlan)#vlan 210
SoutCentralSwitch(config-vlan)#name CentralAdmin

```

2. Go through the CLI and on Gig0/2 set the access port to 210 (CentralAdmin)


## Deliverables

Central Admin is able to ping the default gateway.

<img width="386" height="483" alt="image" src="https://github.com/user-attachments/assets/de1ff38d-0b50-469d-9b6e-dcfa0a96ca91" />

Central Clinic is able to ping the default gateway.

<img width="484" height="608" alt="image" src="https://github.com/user-attachments/assets/5720f2f9-9a6f-4dcb-810f-4849b6784d8b" />

Clinic can ping Admin

<img width="328" height="364" alt="image" src="https://github.com/user-attachments/assets/19a0a8e2-88f8-43e5-98a7-50f1b4d5cd6a" />

Admin can ping Clinic

<img width="309" height="367" alt="image" src="https://github.com/user-attachments/assets/9b451206-d294-40a2-a22c-fe553ea01e4b" />



***

They could not ping, I discovered the default gateway (clinic) had a typo, fixed it, and everything works

On all switches, I ran this to check

```
show interfaces trunk
show vlan brief
```


