# Switch layer 3:

```
Current configuration : 2686 bytes
!
version 16.3.2
no service timestamps log datetime msec
no service timestamps debug datetime msec
no service password-encryption
!
hostname S1-CSW-01
!
!
enable secret 5 $1$mERr$hx5rVt7rPNoS4wqbXKX7m0
!
!
!
!
!
!
no ip cef
ip routing
!
no ipv6 cef
!
!
!
username admin secret 5 $1$mERr$9cTjUIEqNGurQiFU.ZeCi1
!
!
!
!
!
!
!
!
!
!
ip ssh version 2
ip domain-name s1.formation.local
!
!
spanning-tree mode pvst
spanning-tree vlan 10,20,30 priority 16384
!
!
!
!
!
!
interface GigabitEthernet1/0/1
 description "Vers S1-SW-01 (G0/1)"
 switchport mode trunk
!
interface GigabitEthernet1/0/2
 description "Vers S1-SW-01 (G0/1)"
 switchport mode trunk
!
interface GigabitEthernet1/0/3
 description "Vers S1-SRV-01"
 switchport access vlan 30
 switchport mode access
!
interface GigabitEthernet1/0/4
!
interface GigabitEthernet1/0/5
!
interface GigabitEthernet1/0/6
!
interface GigabitEthernet1/0/7
!
interface GigabitEthernet1/0/8
!
interface GigabitEthernet1/0/9
!
interface GigabitEthernet1/0/10
!
interface GigabitEthernet1/0/11
!
interface GigabitEthernet1/0/12
!
interface GigabitEthernet1/0/13
!
interface GigabitEthernet1/0/14
!
interface GigabitEthernet1/0/15
!
interface GigabitEthernet1/0/16
!
interface GigabitEthernet1/0/17
!
interface GigabitEthernet1/0/18
!
interface GigabitEthernet1/0/19
!
interface GigabitEthernet1/0/20
!
interface GigabitEthernet1/0/21
!
interface GigabitEthernet1/0/22
!
interface GigabitEthernet1/0/23
!
interface GigabitEthernet1/0/24
 no switchport
 ip address 10.1.0.253 255.255.255.252
 duplex auto
 speed auto
!
interface GigabitEthernet1/1/1
!
interface GigabitEthernet1/1/2
!
interface GigabitEthernet1/1/3
!
interface GigabitEthernet1/1/4
!
interface Vlan1
 no ip address
 shutdown
!
interface Vlan10
 description "VLAN PROD GW"
 mac-address 0001.640b.1001
 ip address 10.1.10.254 255.255.255.0
 ip helper-address 10.1.30.1
!
interface Vlan20
 description "VLAN IT GW"
 mac-address 0001.640b.1002
 ip address 10.1.20.254 255.255.255.0
 ip helper-address 10.1.30.1
!
interface Vlan30
 description "VLAN SRV GW"
 mac-address 0001.640b.1003
 ip address 10.1.30.254 255.255.255.0
!
router ospf 1
 log-adjacency-changes
 passive-interface Vlan10
 passive-interface Vlan20
 passive-interface Vlan30
 network 10.1.10.0 0.0.0.255 area 0
 network 10.1.20.0 0.0.0.255 area 0
 network 10.1.30.0 0.0.0.255 area 0
 network 10.1.0.252 0.0.0.3 area 0
!
ip classless
!
ip flow-export version 9
!
!
access-list 2 permit 10.1.20.0 0.0.0.255
access-list 2 permit 10.2.20.0 0.0.0.255
!
!
!
!
!
line con 0
!
line aux 0
!
line vty 0 4
 access-class 2 in
 login local
 transport input ssh
line vty 5 15
 access-class 2 in
 login local
 transport input ssh
!
!
!
!
end
```