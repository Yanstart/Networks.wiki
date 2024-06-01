
### Configuration Complète

#### Router 1941 (ISP-01)

**Hostnames et Descriptions**
```bash
enable
configure terminal
hostname ISP-01
interface G0/0
description Connection to ISP Pool S1
ip address 200.1.0.254 255.255.255.0
ipv6 address 2001:db8:1:1::254/64
no shutdown
exit
interface G0/1/0
description Connection to ISP Pool S2
ip address 200.2.0.1 255.255.255.0
ipv6 address 2001:db8:BEEF::1/64
no shutdown
exit
interface G0/0/0
description Backup Line
ip address dhcp
ipv6 address dhcp
no shutdown
exit
```

**OSPFv2 et OSPFv3**
```bash
router ospf 1
router-id 3.3.3.3
network 200.1.0.0 0.0.0.255 area 0
network 200.2.0.0 0.0.0.255 area 0
exit
ipv6 router ospf 1
router-id 3.3.3.3
exit
interface G0/0
ipv6 ospf 1 area 0
ip ospf 1 area 0
exit
interface G0/1/0
ipv6 ospf 1 area 0
ip ospf 1 area 0
exit
interface G0/0/0
ipv6 ospf 1 area 0
ip ospf 1 area 0
exit
```

**NAT**
```bash
ip nat inside source list 1 interface G0/0 overload
access-list 1 permit 10.1.0.0 0.0.255.255
interface G0/0
ip nat outside
exit
interface G0/1/0
ip nat outside
exit
interface G0/0/0
ip nat inside
exit
```

**ACL**
```bash
access-list 101 permit ip 10.1.0.0 0.0.255.255 any
ipv6 access-list ALLOW-ALL
permit ipv6 any any
interface G0/0
ip access-group 101 in
ipv6 traffic-filter ALLOW-ALL in
exit
```

**SNMP**
```bash
snmp-server community public RO
snmp-server community private RW
```

**Syslog**
```bash
logging 192.168.1.1
```

**AAA**
```bash
aaa new-model
aaa authentication login default local
aaa authorization exec default local
username admin secret adminpassword
```

#### Router 1941 (S1-RT01)

**Hostnames et Descriptions**
```bash
enable
configure terminal
hostname S1-RT01
interface G0/0
description DHCP Connection
ip address dhcp
ipv6 address dhcp
no shutdown
exit
interface G0/1/0
description Connection to S1-CSW-01
ip address 10.1.1.1 255.255.255.0
ipv6 address 2001:db8:cafe:11::1/64
no shutdown
exit
```

**HSRP**
```bash
interface G0/1/0
standby 1 ip 10.1.1.1
standby 1 priority 110
standby 1 preempt
standby 1 track 1 decrement 20
exit
```

**OSPFv2 et OSPFv3**
```bash
router ospf 1
router-id 1.1.1.1
network 10.1.1.0 0.0.0.255 area 0
exit
ipv6 router ospf 1
router-id 1.1.1.1
exit
interface G0/0
ipv6 ospf 1 area 0
ip ospf 1 area 0
exit
interface G0/1/0
ipv6 ospf 1 area 0
ip ospf 1 area 0
exit
```

**DHCP**
```bash
ip dhcp pool VLAN2
network 10.1.2.0 255.255.255.0
default-router 10.1.2.1
dns-server 1.1.1.1
exit
ipv6 dhcp pool VLAN2
address prefix 2001:db8:cafe:11::/64
dns-server 2001:db8:1:1::1
exit
```

**SNMP**
```bash
snmp-server community public RO
snmp-server community private RW
```

**Syslog**
```bash
logging 192.168.1.1
```

**AAA**
```bash
aaa new-model
aaa authentication login default local
aaa authorization exec default local
username admin secret adminpassword
```

#### Router 1941 (S2-RT01)

**Hostnames et Descriptions**
```bash
enable
configure terminal
hostname S2-RT01
interface G0/0
description DHCP Connection
ip address dhcp
ipv6 address dhcp
no shutdown
exit
interface G0/1/0
description Connection to S2-CSW-01
ip address 10.2.1.1 255.255.255.0
ipv6 address 2001:db8:cafe:21::1/64
no shutdown
exit
```

**HSRP**
```bash
interface G0/1/0
standby 1 ip 10.2.1.1
standby 1 priority 110
standby 1 preempt
standby 1 track 1 decrement 20
exit
```

**OSPFv2 et OSPFv3**
```bash
router ospf 1
router-id 2.2.2.2
network 10.2.1.0 0.0.0.255 area 0
exit
ipv6 router ospf 1
router-id 2.2.2.2
exit
interface G0/0
ipv6 ospf 1 area 0
ip ospf 1 area 0
exit
interface G0/1/0
ipv6 ospf 1 area 0
ip ospf 1 area 0
exit
```

**DHCP**
```bash
ip dhcp pool VLAN3
network 10.2.1.0 255.255.255.0
default-router 10.2.1.1
dns-server 1.1.1.1
exit
ipv6 dhcp pool VLAN3
address prefix 2001:db8:cafe:21::/64
dns-server 2001:db8:1:1::1
exit
```

**SNMP**
```bash
snmp-server community public RO
snmp-server community private RW
```

**Syslog**
```bash
logging 192.168.1.1
```

**AAA**
```bash
aaa new-model
aaa authentication login default local
aaa authorization exec default local
username admin secret adminpassword
```

### Configuration des Switches

#### Switch S1-CSW-01, S1-CSW-02

**Hostnames et Descriptions**
```bash
enable
configure terminal
hostname S1-CSW-01
interface range Fa0/1 - 12
description SERVER VLAN 2
switchport mode access
switchport access vlan 2
no shutdown
exit
interface range Fa0/13 - 24
description PROD VLAN 3
switchport mode access
switchport access vlan 3
no shutdown
exit
interface range Fa1/1 - 24
description IT VLAN 4
switchport mode access
switchport access vlan 4
no shutdown
exit
```

**VLANs**
```bash
vlan 2
name SERVER
exit
vlan 3
name PROD
exit
vlan 4
name IT
exit
```

**VTP**
```bash
vtp domain formation
vtp password cisco
vtp mode server
exit
```

**SNMP**
```bash
snmp-server community public RO
snmp-server community private RW
```

**Syslog**
```bash
logging 192.168.1.1
```

**AAA**
```bash
aaa new-model
aaa authentication login default local
aaa authorization exec default local
username admin secret adminpassword
```

#### Switch S2-CSW-01

**Hostnames et Descriptions**
```bash
enable
configure terminal
hostname S2-CSW-01
interface range Fa0/1 - 24
description PROD VLAN 3
switchport mode access
switchport access vlan 3
no shutdown
exit
interface range Fa1/1 - 24
description IT VLAN 4
switchport mode access
switchport access vlan 4
no shutdown
exit
```

**VLANs**
```bash
vlan 3
name PROD
exit
vlan 4
name

 IT
exit
```

**VTP**
```bash
vtp domain formation
vtp password cisco
vtp mode server
exit
```

**SNMP**
```bash
snmp-server community public RO
snmp-server community private RW
```

**Syslog**
```bash
logging 192.168.1.1
```

**AAA**
```bash
aaa new-model
aaa authentication login default local
aaa authorization exec default local
username admin secret adminpassword
```

### Configuration des Switches d'Accès

#### Switch S1-SW-09, S1-SW-01

**Hostnames et Descriptions**
```bash
enable
configure terminal
hostname S1-SW-01
interface G0/0
description Trunk to S1-CSW-01
switchport mode trunk
switchport trunk allowed vlan 2,3,4
no shutdown
exit
interface range Fa0/1 - 24
description SERVER VLAN 2
switchport mode access
switchport access vlan 2
no shutdown
exit
interface range Fa1/1 - 24
description PROD VLAN 3
switchport mode access
switchport access vlan 3
no shutdown
exit
```

#### Switch S2-SW-01

**Hostnames et Descriptions**
```bash
enable
configure terminal
hostname S2-SW-01
interface G0/0
description Trunk to S2-CSW-01
switchport mode trunk
switchport trunk allowed vlan 3,4
no shutdown
exit
interface range Fa0/1 - 24
description PROD VLAN 3
switchport mode access
switchport access vlan 3
no shutdown
exit
interface range Fa1/1 - 24
description IT VLAN 4
switchport mode access
switchport access vlan 4
no shutdown
exit
```

### Configuration des Serveurs en Dual Stack

#### Serveur-PT (S1-SRV-01)

**Hostnames et Descriptions**
```bash
enable
configure terminal
hostname S1-SRV-01
interface G0/0
description Connection to S1-SW-09
ip address 10.1.2.209 255.255.255.0
ipv6 address 2001:db8:cafe:11::209/64
no shutdown
exit
ip dhcp pool LAN
network 10.1.2.0 255.255.255.0
default-router 10.1.2.1
dns-server 1.1.1.1
exit
ipv6 dhcp pool LAN
address prefix 2001:db8:cafe:11::/64
dns-server 2001:db8:1:1::1
exit
```

### Configuration des PCs et Laptops en Dual Stack

#### PC-PT (PROD-01, PROD-02)

**Hostnames et Descriptions**
```bash
enable
configure terminal
hostname PROD-01
interface FastEthernet0
description Connection to S1-SW-01
ip address dhcp
ipv6 address dhcp
no shutdown
exit
```

#### Laptop-PT (IT-01, IT-02)

**Hostnames et Descriptions**
```bash
enable
configure terminal
hostname IT-01
interface Wireless0
description Wireless Connection
ip address dhcp
ipv6 address dhcp
no shutdown
exit
```

### Tests de Vérification

1. **Vérifier les VLANs**
```bash
show vlan brief
```

2. **Vérifier HSRP**
```bash
show standby brief
```

3. **Vérifier les IPs**
```bash
show ip interface brief
```

4. **Tester la connectivité en Dual Stack**
```bash
ping 10.1.1.1
ping 2001:db8:cafe:11::1
ping 10.2.1.1
ping 2001:db8:cafe:21::1
ping 200.1.0.254
ping 2001:db8:1:1::254
```

5. **Vérifier les configurations NAT et ACL**
```bash
show ip nat translations
show access-lists
show ipv6 access-lists
```

6. **Vérifier les configurations SNMP et Syslog**
```bash
show running-config | include snmp
show logging
```

7. **Vérifier les configurations AAA**
```bash
show running-config | include aaa
```
### configuration ssh et telnet

Oui, vous pouvez configurer vos routeurs et commutateurs pour permettre l'accès via SSH (Secure Shell) ou Telnet. Cependant, il est recommandé d'utiliser SSH car il est sécurisé, tandis que Telnet transmet les données en texte clair et est considéré comme non sécurisé.


### Configuration Complète de l'Accès SSH et Telnet sur un Commutateur

Voici un exemple de configuration complète combinant SSH et Telnet pour un commutateur :

```bash
enable
configure terminal
hostname S1-CSW-01

# Définir un nom de domaine
ip domain-name formation.lab

# Générer des clés RSA
crypto key generate rsa
# Lorsqu'on vous le demande, choisissez une taille de clé d'au moins 1024 bits
# Exemple: 1024

# Configurer un nom d'utilisateur et un mot de passe
username admin privilege 15 secret adminpassword

# Configurer les lignes VTY pour SSH et Telnet
line vty 0 4
login local
transport input ssh telnet
exit

# Activer SSH version 2
ip ssh version 2

# Configurer un timeout pour les sessions SSH
ip ssh time-out 60
ip ssh authentication-retries 2

exit
```