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

1. You may need to remove the current config on switches from prior labs, To delete the current config, the command is “write erase”
Then “reload” to reboot switch

NOTE: This will not delete the VLAN database so you may need to clean that up with vlan commands
``` sh
enable
write erase
reload

```

2. Configure your group’s MLS (MultiLayer Switch)

Set hostname to proper name: Central-MLS

<img width="573" height="212" alt="{522363CB-78CE-40A8-BBB3-227F30A10D58}" src="https://github.com/user-attachments/assets/988580c1-efe1-4d78-ad6e-3bcb42594909" />


Set layer 3 (ip routing): 

Define appropriate VLANs (no GUI - so need to do from CLI):



Create appropriate VLAN interfaces to act as the default gateway for the Distribution Area VLANs
Configure trunk ports to the edge switches
Before setting switchport trunk mode, you need to configure the “encapsulation” 
On each trunk port, “switchport trunk encapsulation dot1q”
This defines how the packets are “tagged”
Save Configuration


