### Connexion des Équipements
La topologie décrite ci-dessous devrait permettre de configurer et de tester tous les concepts listés. Assure-toi que chaque équipement est connecté comme spécifié pour éviter toute confusion lors de la configuration.

### Suivi de la Configuration

1. **Configurer la base de S1-CSW-01 et R1.**
2. **Configurer les VLANs et VTP.**
3. **Configurer les trunks et EtherChannel.**
4. **Configurer le routage dynamique sur R1, R2, R3.**
5. **Configurer NAT et ACL sur R1, R2.**
6. **Configurer HSRP sur R1, R2.**
7. **Configurer SNMP et Syslog sur tous les routeurs.**
8. **Configurer AAA sur tous les routeurs.**
9. **Configurer WIFI sur WRT300N.**
10. **Configurer les tunnels IPv6 entre S1-L3 et S2-L3.**

Si tout est en ordre, nous pouvons commencer par la première étape de configuration. Ajoute ces équipements et connexions dans Cisco Packet Tracer.

### Topologie Réseau 

1. **Commutateurs (L2 et L3)**
   - **S1-CSW-01** (Cisco 2960)
   - **S2-CSW-01** (Cisco 2960)
   - **S3-CSW-01** (Cisco 2960)
   - **S1-L3** (Cisco 3560)
   - **S2-L3** (Cisco 3560)

2. **Routeurs**
   - **R1** (Cisco 2911)
   - **R2** (Cisco 2911)
   - **R3** (Cisco 2911)
   - **ISP** (Cisco 2911)
   - **PC-Internet** (PC pour simuler Internet)

3. **Point d'accès WIFI**
   - **WIFI-AP** (Cisco WRT300N)

4. **Clients**
   - **PC1**, **PC2**, **PC3**

5. **Serveur**
   - **Server**

#### Connexions et Ports Révisés

1. **Connexions des Commutateurs**

   - **S1-CSW-01** à **S1-L3**:
     - **Fa0/1** (S1-CSW-01) à **Gi0/1** (S1-L3)
   - **S2-CSW-01** à **S2-L3**:
     - **Fa0/1** (S2-CSW-01) à **Gi0/1** (S2-L3)
   - **S3-CSW-01** à **S2-L3**:
     - **Fa0/1** (S3-CSW-01) à **Gi0/2** (S2-L3)
   - **Trunks entre S1-CSW-01, S2-CSW-01 et S3-CSW-01**:
     - **Fa0/13** à **Fa0/14** sur chaque commutateur

2. **Connexions des Routeurs pour HSRP**

   - **R1** et **R2** connectés à **S1-L3**:
     - **Gi0/0** (R1) à **Gi0/2** (S1-L3)
     - **Gi0/0** (R2) à **Gi0/3** (S1-L3)
   - **R3** connecté à **S2-L3**:
     - **Gi0/0** (R3) à **Gi0/2** (S2-L3)
   - **R1** connecté à **ISP**:
     - **Gi0/1** (R1) à **Gi0/0** (ISP)
   - **R2** connecté à **ISP**:
     - **Gi0/1** (R2) à **Gi0/1** (ISP)

3. **Connexions du Point d'accès WIFI**

   - **WIFI-AP** (Cisco WRT300N) à **S1-CSW-01**:
     - **Ethernet port** (WIFI-AP) à **Fa0/3** (S1-CSW-01)

4. **Connexions des Clients et Serveur**

   - **PC1** à **S1-CSW-01**:
     - **Fa0/4** (S1-CSW-01)
   - **PC2** à **S2-CSW-01**:
     - **Fa0/4** (S2-CSW-01)
   - **PC3** à **S3-CSW-01**:
     - **Fa0/4** (S3-CSW-01)
   - **Server** à **S1-CSW-01**:
     - **Fa0/5** (S1-CSW-01)

### Plages d'Adresses IPv4 et IPv6

1. **VLAN 10 (Servers)**
   - IPv4: 192.168.10.0/24
   - IPv6: 2001:db8:10::/64

2. **VLAN 20 (Production)**
   - IPv4: 192.168.20.0/24
   - IPv6: 2001:db8:20::/64

3. **VLAN 30 (IT)**
   - IPv4: 192.168.30.0/24
   - IPv6: 2001:db8:30::/64

4. **Réseau entre R1, R2 et ISP**
   - IPv4: 203.0.113.0/30 (entre R1 et ISP)
   - IPv4: 203.0.113.4/30 (entre R2 et ISP)
   - IPv6: 2001:db8:1::/64

5. **DHCP Pool**
   - Configuré sur le routeur R1 pour les VLANs

### Connexions Vérifiées pour Chaque Concept

1. **Configuration de Base des Commutateurs et Routeurs**
   - S1-CSW-01, S2-CSW-01, S3-CSW-01, S1-L3, S2-L3, R1, R2, R3, ISP.

2. **VLAN et VTP**
   - Configuré sur S1-CSW-01, S2-CSW-01, S3-CSW-01 pour les VLANs 10, 20, 30.

3. **Trunks et EtherChannel**
   - Trunks configurés entre S1-CSW-01, S2-CSW-01 et S3-CSW-01 sur les ports Fa0/13-14.
   - EtherChannel configuré sur S1-CSW-01, S2-CSW-01, S3-CSW-01.

4. **Routage Dynamique (EIGRP et OSPF)**
   - R1, R2 et R3 configurés pour EIGRP et OSPF pour IPv4 et IPv6.

5. **NAT (Network Address Translation)**
   - NAT configuré sur R1, R2 pour la translation d'adresses.

6. **ACL (Access Control Lists)**
   - ACL configurées sur R1, R2 pour IPv4 et IPv6.

7. **HSRP (Hot Standby Router Protocol)**
   - R1 et R2 configurés pour HSRP sur le réseau 192.168.10.0/24.

8. **SNMP (Simple Network Management Protocol)**
   - SNMP configuré sur R1, R2, R3, ISP pour le monitoring.

9. **Syslog**
   - Syslog configuré sur R1, R2, R3, ISP pour la journalisation des événements.

10. **AAA (Authentication, Authorization, Accounting)**
    - AAA configuré sur R1, R2, R3, ISP.

11. **WIFI**
    - WIFI configuré sur le WRT300N.

12. **Switch L3 et Tunnels IPv6**
    - Tunnels IPv6 configurés entre S1-L3 et S2-L3.

