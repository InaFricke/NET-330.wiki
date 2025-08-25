## How to reset a Cisco Router Password.

[retired routers](https://www.cisco.com/c/en/us/support/docs/routers/1700-series-modular-access-routers/22187-pswdrec-1700.html)

Have Putty or some other terminal program running on port connected to the router console cable
As router starts to boot send a break signal (Ctrl-Break on Putty)
This should put the router in ROMMON mode. 
Type confreg 0x2142  This sets a bit in the router to bypass the startup configuration
Type reset to reboot the router. 
Respond no to all startup questions
Type enable  to get into privileged mode
Get the startup configuration into memory: copy startup-config running-config
Enter configuration mode by typing: configure terminal
Set a password by typing enable secret aSecretPassword
Put the configuration register back to boot from startup: config-register 0x2102
Save your password: copy running-config starup-config
You can now reboot or restart your router.
 

## Reset Startup to default
1. From putty press ctrl-break while router stats booting

2. at rommon prompt type confreg 0x2142

3. at rommon prompt type reset to restart the router

4. When the router offers to go through setup type no

5.
 at Router> prompt type enable to enter the privileged enable mode.

6. at Router# prompt type copy running-config startup-config

7. at Router# prompt type config t

8. at the config prompt type config-register 0x2102

9. type exit to leave config mode

10. type write memory to create a configuration

11. type reload to reload