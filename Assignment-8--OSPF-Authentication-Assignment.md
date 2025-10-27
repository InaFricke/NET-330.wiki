
### Configuring OSPF authentication: 

https://www.letsconfig.com/how-to-configure-ospf-authentication/

#### Border router 1

```sh
ena
configure terminal
interface GigabitEthernet0/0
ip ospf authentication message-digest
ip ospf message-digest-key 1 md5 roxirules
exit
```

#### DataCenter Router 3

```sh
ena
configure terminal

interface GigabitEthernet0/0
ip ospf authentication message-digest
ip ospf message-digest-key 1 md5 roxirules
exit

interface GigabitEthernet0/1
ip ospf authentication message-digest
ip ospf message-digest-key 1 md5 roxirules
exit

interface GigabitEthernet0/2
ip ospf authentication message-digest
ip ospf message-digest-key 1 md5 roxirules
exit
```

#### East Router 2

```sh
ena
configure terminal
interface GigabitEthernet0/0
ip ospf authentication message-digest
ip ospf message-digest-key 1 md5 roxirules
exit
```

#### West Router 4

```sh
ena
configure terminal
interface GigabitEthernet0/0
ip ospf authentication message-digest
ip ospf message-digest-key 1 md5 roxirules
exit
```

### Test to confirm

`sh ip ospf interface`

<img width="544" height="275" alt="{43AA9AF6-271B-4EEB-9AF0-C0FAF239891A}" src="https://github.com/user-attachments/assets/69dcb751-1971-447e-a107-e460c48edfeb" />
