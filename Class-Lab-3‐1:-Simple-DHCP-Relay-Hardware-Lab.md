# Class Lab 3-1: Simple DHCP Relay Hardware Lab

## Simple DHCP Relay - Hardware Lab

#### Equipment:

* 1841 router will be an 1841 router!

* 2960 switches can be small Netgear switches for simplicity

* Laptop/server can be Foster Workstations booted to Kali Linux Thumbdrives 

#### Lab Setup

1. Plug everything in

2. Use ethernet cables to connect gear use Ethernet ports on the 1841 (and not the Serial ports)

3. Download putty / open putty

4. Under Connection - Go to Serial and enter the following
```sh
Serial Line to Connect: COM port from Step 2
Bits per sec    :  9600 
Data bits       :     8 
Parity          :  none 
Stop bits       :     1 
Flow control    :  none
Under Session - Select Serial and change the COM port to the # from Step 2:
Click Open 
```

<img width="491" height="458" alt="{0E526A9C-0875-4D63-B613-6B2F10B99AA5}" src="https://github.com/user-attachments/assets/5f66e719-0034-4891-8b46-67d563982d86" />

<img width="439" height="442" alt="{69041455-05A4-462E-A525-67A906DCB76A}" src="https://github.com/user-attachments/assets/07fae85d-0842-4e93-a662-bb7f338c6c7f" />

4. Configure router

```sh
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

5. `show run` space down until you find it

6. You will Use Bootable Kali Thumbdrives for Foster Laptop and Skiff Server - but do not connect them to switches yet!

#### Set-up DHCP on Skiff Server (live Kali)

1. Leave the Skiff/Kali Live system on the Ireland Network (make sure you have Internet Access)

2. Open a terminal and add `sudo apt update`

3. Install isc dhcp server `sudo apt install isc-dhcp-server`

4. Disconnect Skiff/Kali NUC from Ireland network and connect to your Skiff Switch


***

# GROUP MEMBERS STEPS


1. Leave the Skiff/Kali Live system on the Ireland Network (make sure you have Internet Access)
Open a terminal and update:

`sudo apt update`

2. Install isc dhcp server:

`sudo apt install isc-dhcp-server -y`

Disconnect Skiff/Kali NUC from Ireland network and connect to your Skiff Switch Configure default interface
Edit:

`sudo nano /etc/default/isc-dhcp-server`

Set:

INTERFACESv4="eth0"
(replace eth0 with your NIC if different)

#### Configure DHCP subnets

Edit: sudo nano /etc/dhcp/dhcpd.conf

Append:

``` sh 

subnet 192.168.1.0 netmask 255.255.255.0 {
  range 192.168.1.200 192.168.1.205;
  option routers 192.168.1.1;
}

subnet 192.168.3.0 netmask 255.255.255.0 {
  range 192.168.3.200 192.168.3.205;
  option routers 192.168.3.1;
}

```

Assign static IP to server

```
sudo ip addr flush dev eth0
sudo ip addr add 192.168.1.100/24 dev eth0
sudo ip link set eth0 up
ip addr show eth0

```
Expected:

`inet 192.168.1.100/24 brd 192.168.1.255 scope global eth0`

Restart DHCP service

```
sudo systemctl restart isc-dhcp-server
sudo systemctl status isc-dhcp-server

```













***


8. Update Cisco router with "ip helper-address" on the Foster interface using the ip address of the DHCP server (e.g. 192.168.1.100)

`ip helper-address 192.168.1.100`

```
Router(config)#interface fastethernet0/0
Router(config-if)#ip helper-address 192.168.1.100
```

### Getting DHCP to work for Foster laptop

1. Make sure it's on DHCP for IP addressing

2. Set Foster laptop to DHCP and obtain address and IP config

3. If it works, you should be able to ping the Skiff server

## Deliverables

#### screenshot of "ip addr" command on Foster laptop showing the DHCP assignment

<img width="2012" height="1198" alt="image" src="https://github.com/user-attachments/assets/1852493b-9952-4897-90e9-a99544916247" />


#### screenshot of the contents of "/var/lib/dhcp/dhcpd.leases" on skiff server showing DHCP lease

<img width="1044" height="1348" alt="image" src="https://github.com/user-attachments/assets/c9a2a260-0755-4199-b704-2b94f8fb4803" />
