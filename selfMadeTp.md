### Étape 1: Configuration de Base des Commutateurs et Routeurs

Commençons par configurer la base des commutateurs et des routeurs. 

#### Configuration de Base des Commutateurs

1. **S1-CSW-01**

```
enable
configure terminal
hostname S1-CSW-01
ip domain-name formation.lab
crypto key generate rsa
1024
username admin privilege 15 secret adminpassword
interface range fa0/1-5
no shutdown
exit
```

2. **S2-CSW-01**

```
enable
configure terminal
hostname S2-CSW-01
ip domain-name formation.lab
crypto key generate rsa
1024
username admin privilege 15 secret adminpassword
interface range fa0/1-2, fa0/3
no shutdown
exit
```

3. **S3-CSW-01**

```
enable
configure terminal
hostname S3-CSW-01
ip domain-name formation.lab
crypto key generate rsa
1024
username admin privilege 15 secret adminpassword
interface range fa0/1-2, fa0/3
no shutdown
exit
```

4. **S1-L3**

```
enable
configure terminal
hostname S1-L3
ip domain-name formation.lab
crypto key generate rsa
1024
username admin privilege 15 secret adminpassword
interface range gi0/0-1
no shutdown
exit
```

5. **S2-L3**

```
enable
configure terminal
hostname S2-L3
ip domain-name formation.lab
crypto key generate rsa
1024
username admin privilege 15 secret adminpassword
interface range gi0/0-1
no shutdown
exit
```

#### Configuration de Base des Routeurs

1. **R1**

```
enable
configure terminal
hostname R1
ip domain-name formation.lab
crypto key generate rsa
1024
username admin privilege 15 secret adminpassword
interface g0/0
description Connection to S1-CSW-01
ip address 192.168.10.1 255.255.255.0
ipv6 address 2001:db8:10::1/64
no shutdown
exit
interface g0/1
description Connection to ISP
ip address 203.0.113.1 255.255.255.252
ipv6 address 2001:db8:1::1/64
no shutdown
exit
```

2. **R2**

```
enable
configure terminal
hostname R2
ip domain-name formation.lab
crypto key generate rsa
1024
username admin privilege 15 secret adminpassword
interface g0/0
description Connection to S2-CSW-01
ip address 192.168.20.1 255.255.255.0
ipv6 address 2001:db8:20::1/64
no shutdown
exit
```

3. **R3**

```
enable
configure terminal
hostname R3
ip domain-name formation.lab
crypto key generate rsa
1024
username admin privilege 15 secret adminpassword
interface g0/0
description Connection to S3-CSW-01
ip address 192.168.30.1 255.255.255.0
ipv6 address 2001:db8:30::1/64
no shutdown
exit
```

4. **ISP**

```
enable
configure terminal
hostname ISP
ip domain-name formation.lab
crypto key generate rsa
1024
username admin privilege 15 secret adminpassword
interface g0/0
description Connection to R1
ip address 203.0.113.2 255.255.255.252
ipv6 address 2001:db8:1::2/64
no shutdown
exit
interface g0/1
description Connection to PC-Internet
ip address 198.51.100.1 255.255.255.0
ipv6 address 2001:db8:100::1/64
no shutdown
exit
```

5. **PC-Internet** (Configurer avec une adresse IP statique)
   - IPv4: 198.51.100.2/24
   - IPv6: 2001:db8:100::2/64
   - Passerelle: 198.51.100.1 (IPv4), 2001:db8:100::1 (IPv6)

### Étape 2: Configuration des VLANs et VTP

1. **S1-CSW-01**

```
vlan 10
name Servers
vlan 20
name Production
vlan 30
name IT
exit
interface range fa0/1-2, fa0/13-14
switchport mode trunk
switchport trunk allowed vlan 10,20,30
no shutdown
exit
vtp domain formation
vtp password cisco
vtp mode server
exit
```

2. **S2-CSW-01 et S3-CSW-01**

```
vlan 10
name Servers
vlan 20
name Production
vlan 30
name IT
exit
interface range fa0/1-2, fa0/13-14
switchport mode trunk
switchport trunk allowed vlan 10,20,30
no shutdown
exit
vtp domain formation
vtp password cisco
vtp mode client
exit
```

### Étape 3: Trunks et EtherChannel

1. **S1-CSW-01**

```
interface range fa0/13-14
switchport mode trunk
channel-group 1 mode active
no shutdown
exit
interface port-channel 1
switchport mode trunk
switchport trunk allowed vlan 10,20,30
no shutdown
exit
```

Répète la configuration d'EtherChannel pour **S2-CSW-01** et **S3-CSW-01**.

### Étape 4: Routage Dynamique

1. **R1**

```
router eigrp 1
network 192.168.10.0 0.0.0.255
network 203.0.113.0 0.0.0.3
exit
ipv6 router eigrp 1
exit
interface g0/0
ipv6 eigrp 1
exit
interface g0/1
ipv6 eigrp 1
exit
```

Répète pour **R2** et **R3** avec les adresses IP appropriées.

### Étape 5: NAT et ACL

1. **R1**

```
interface g0/0
ip nat inside
exit
interface g0/1
ip nat outside
exit
ip nat inside source list 1 interface g0/1 overload
access-list 1 permit 192.168.10.0 0.0.0.255
```

Répète pour les autres routeurs en ajustant les interfaces.

### Étape 6: HSRP

1. **R1**

```
interface g0/0
standby 1 ip 192.168.10.254
standby 1 priority 110
standby 1 preempt
standby 1 track 1 decrement 20
exit
```

Répète pour **R2** et **R3**.

### Étape 7: SNMP et Syslog

1. **R1**

```
snmp-server community public RO
snmp-server community private RW
logging 192.168.10.1
```

Répète pour les autres équipements.

### Étape 8: AAA

1. **R1**

```
aaa new-model
aaa authentication login default local
aaa authorization exec default local
username admin secret adminpassword
```

Répète pour les autres équipements.

### Étape 9: WIFI

1. **WRT300N**

- Configure les paramètres WIFI de base via l'interface web.

### Étape 10: Switch L3 et Tunnels IPv6

1. **S1-L3 et S2-L3**

```
interface tunnel 0
ip address 192.168.3.1 255.255.255.0
ipv6 address 2001:db8:3::1/64
tunnel source gi0/1
tunnel mode ipv6ip
tunnel destination <IP_DESTINATION>
no shutdown
exit
```

Répète pour les deux switches L3.

### Vérification des Configurations
