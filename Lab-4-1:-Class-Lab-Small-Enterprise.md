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
