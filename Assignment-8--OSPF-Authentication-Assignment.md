1. Research OSPF authentication and submit the following:

A paragraph in your own words on potential security issues related to OSPF if authentication is not used

A paragraph in your own words on how OSPF authentication works and the most common methods 

2. Configuring OSPF authentication:  Using the Packet Tracer Network from the OSPF PT Lab:

Document in writing and submit the configuration required to set-up OSPF Authentication on Routers 1 through 4. List the specific configuration lines for each router.

Configure OSPF Authentication in the Packet Tracer file from the class lab. Submit the Packet Tracer file with OSPF Authentication in effect.


R1(config-if)# ip ospf authentication message-digest
R1(config-if)# ip ospf message-digest-key 1 md5 letsconfig
show ip ospf interface