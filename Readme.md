#  Projet Réseau : DHCP + DNS + NAT sur Cisco

##  Objectif du projet

Simuler une petie infrastructure réseau  dans Cisco Packet Tracer avec :
- Un routeur configuré pour distribuer des adresses IP dynamiques (DHCP)
- Un serveur DNS local pour la résolution de noms internes
- Une configuration NAT permettant l’accès simulé à Internet

---

## Architecture réseau

- Routeur Cisco 2811
- Switch central
- 2 PC clients en DHCP
- 1 serveur DNS local
- Interface WAN simulée (Serial0/3/0)

 LAN : 192.168.10.0/24  
 WAN : 200.1.1.1/30 (simulé)


##  Configuration du routeur

###  Interfaces
```bash
interface FastEthernet0/0
 ip address 192.168.10.1 255.255.255.0
 no shutdown

interface Serial0/3/0
 ip address 200.1.1.1 255.255.255.252
 no shutdown
 🔸 DHCP
bash
ip dhcp excluded-address 192.168.10.1 192.168.10.10

ip dhcp pool LAN
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
 dns-server 192.168.10.5
🔸 NAT
bash
access-list 1 permit 192.168.10.0 0.0.0.255

interface FastEthernet0/0
 ip nat inside

interface Serial0/3/0
 ip nat outside

ip nat inside source list 1 interface Serial0/3/0 overload
ip route 0.0.0.0 0.0.0.0 Serial0/3/0
🖥️ Configuration du serveur DNS
IP : 192.168.10.5

DNS activé dans l’onglet Services

www.test.local → 192.168.10.5

 Tests réalisés
 DHCP
Les  PC reçoivent une IP dynamique ( 192.168.10.11, 192.168.10.12)

Vérification avec ipconfig et show ip dhcp binding

DNS
bash
ping www.test.local
Résultat :

Code
Reply from 192.168.10.5: bytes=32 time<1ms TTL=128
 NAT
show ip nat translations affiche les traductions

Le ping vers 8.8.8.8 échoue (normal dans Packet Tracer)

Note : Comme packet Tracer ne simule pas Internet réel. Le NAT est correctement configuré, mais le ping vers 8.8.8.8 échoue car aucune passerelle externe n’est simulée.


###Compétences mobilisées

Configuration DHCP, DNS et NAT sur Cisco

Simulation réseau complète

Troubleshooting IP et vérification des services

Documentation technique et pédagogique