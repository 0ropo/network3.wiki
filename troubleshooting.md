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


# Switch-1 S1 

```
Current configuration : 1880 bytes
!
version 12.2
no service timestamps log datetime msec
no service timestamps debug datetime msec
no service password-encryption
!
hostname S1-SW-01
!
enable secret 5 $1$mERr$hx5rVt7rPNoS4wqbXKX7m0
!
!
!
ip domain-name s1.formation.local
!
username admin secret 5 $1$mERr$9cTjUIEqNGurQiFU.ZeCi1
!
!
!
spanning-tree mode pvst
spanning-tree extend system-id
spanning-tree vlan 10,20,30 priority 20480
spanning-tree vlan 1 priority 24576
!
interface FastEthernet0/1
 description "Vers PC VLAN 10"
 switchport access vlan 10
 switchport mode access
!
interface FastEthernet0/2
 description "Vers PC VLAN 20"
 switchport access vlan 20
 switchport mode access
!
interface FastEthernet0/3
!
interface FastEthernet0/4
!
interface FastEthernet0/5
!
interface FastEthernet0/6
!
interface FastEthernet0/7
!
interface FastEthernet0/8
!
interface FastEthernet0/9
!
interface FastEthernet0/10
!
interface FastEthernet0/11
!
interface FastEthernet0/12
!
interface FastEthernet0/13
!
interface FastEthernet0/14
!
interface FastEthernet0/15
!
interface FastEthernet0/16
!
interface FastEthernet0/17
!
interface FastEthernet0/18
!
interface FastEthernet0/19
!
interface FastEthernet0/20
!
interface FastEthernet0/21
!
interface FastEthernet0/22
!
interface FastEthernet0/23
!
interface FastEthernet0/24
!
interface GigabitEthernet0/1
 description "Vers S1-CSW-01 (G1/0/1)"
 switchport mode trunk
!
interface GigabitEthernet0/2
 description "Vers S1-SW-02 (G0/2)"
 switchport mode trunk
!
interface Vlan1
 no ip address
 shutdown
!
interface Vlan20
 description "SVI management"
 ip address 10.1.20.241 255.255.255.0
!
ip default-gateway 10.1.20.254
!
!
!
!
access-list 2 permit 10.1.20.0 0.0.0.255
access-list 2 permit 10.2.20.0 0.0.0.255
line con 0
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
# Switch-2 S1

````

````

# Routeur S1

````

Current configuration : 1596 bytes
!
version 15.1
no service timestamps log datetime msec
no service timestamps debug datetime msec
no service password-encryption
!
hostname S1-RT-01
!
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
no ipv6 cef
!
!
!
username admin secret 5 $1$mERr$9cTjUIEqNGurQiFU.ZeCi1
!
!
license udi pid CISCO2911/K9 sn FTX1524BESB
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
!
!
spanning-tree mode pvst
!
!
!
!
!
!
interface GigabitEthernet0/0
 description "Vers S1-CSW-01"
 ip address 10.1.0.254 255.255.255.252
 ip nat inside
 duplex auto
 speed auto
!
interface GigabitEthernet0/1
 description "Vers Internet"
 ip address dhcp
 ip nat outside
 duplex auto
 speed auto
!
interface GigabitEthernet0/2
 no ip address
 duplex auto
 speed auto
 shutdown
!
interface GigabitEthernet0/1/0
 description "Vers S2"
 ip address 172.16.12.254 255.255.255.252
 ip nat inside
!
interface Vlan1
 no ip address
 shutdown
!
router ospf 1
 log-adjacency-changes
 passive-interface GigabitEthernet0/1
 network 10.1.0.252 0.0.0.3 area 0
 network 172.16.12.252 0.0.0.3 area 0
 default-information originate
!
ip nat inside source list 1 interface GigabitEthernet0/1 overload
ip classless
ip route 0.0.0.0 0.0.0.0 GigabitEthernet0/1 
!
ip flow-export version 9
!
!
access-list 1 permit 10.1.0.0 0.0.255.255
access-list 1 permit 10.2.0.0 0.0.255.255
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
end
````

# Routeur S2

````
Current configuration : 1941 bytes
!
version 15.1
no service timestamps log datetime msec
no service timestamps debug datetime msec
no service password-encryption
!
hostname S2-RT-01
!
!
!
enable secret 5 $1$mERr$hx5rVt7rPNoS4wqbXKX7m0
!
!
ip dhcp excluded-address 10.2.10.1 10.2.10.50
ip dhcp excluded-address 10.2.10.100 10.2.10.254
ip dhcp excluded-address 10.2.20.1 10.2.20.50
ip dhcp excluded-address 10.2.20.100 10.2.20.254
!
ip dhcp pool POOL_PROD
 network 10.2.10.0 255.255.255.0
 default-router 10.2.10.254
 dns-server 10.1.30.1
ip dhcp pool POOL_IT
 network 10.2.20.0 255.255.255.0
 default-router 10.2.20.254
 dns-server 10.1.30.1
!
!
!
no ip cef
no ipv6 cef
!
!
!
username admin secret 5 $1$mERr$9cTjUIEqNGurQiFU.ZeCi1
!
!
license udi pid CISCO2911/K9 sn FTX1524T677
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
ip domain-name s2.formation.local
!
!
spanning-tree mode pvst
!
!
!
!
!
!
interface GigabitEthernet0/0
 description "Vers S2-SW-01"
 no ip address
 duplex auto
 speed auto
!
interface GigabitEthernet0/0.10
 encapsulation dot1Q 10
 ip address 10.2.10.254 255.255.255.0
!
interface GigabitEthernet0/0.20
 encapsulation dot1Q 20
 ip address 10.2.20.254 255.255.255.0
!
interface GigabitEthernet0/1
 no ip address
 duplex auto
 speed auto
 shutdown
!
interface GigabitEthernet0/2
 no ip address
 duplex auto
 speed auto
 shutdown
!
interface GigabitEthernet0/1/0
 description "Vers S1"
 ip address 172.16.12.253 255.255.255.252
!
interface Vlan1
 no ip address
 shutdown
!
router ospf 1
 log-adjacency-changes
 passive-interface GigabitEthernet0/0
 network 10.2.10.0 0.0.0.255 area 0
 network 10.2.20.0 0.0.0.255 area 0
 network 172.16.12.252 0.0.0.3 area 0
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
end
````

# Switch S2

```
Current configuration : 1756 bytes
!
version 12.2
no service timestamps log datetime msec
no service timestamps debug datetime msec
no service password-encryption
!
hostname S2-SW-01
!
enable secret 5 $1$mERr$hx5rVt7rPNoS4wqbXKX7m0
!
!
!
ip ssh version 2
ip domain-name s2.formation.local
!
username admin secret 5 $1$mERr$9cTjUIEqNGurQiFU.ZeCi1
!
!
!
spanning-tree mode pvst
spanning-tree extend system-id
!
interface FastEthernet0/1
 description "Vers PC VLAN 10"
 switchport access vlan 10
 switchport mode access
!
interface FastEthernet0/2
 description "Vers PC VLAN 20"
 switchport access vlan 20
 switchport mode access
!
interface FastEthernet0/3
!
interface FastEthernet0/4
!
interface FastEthernet0/5
!
interface FastEthernet0/6
!
interface FastEthernet0/7
!
interface FastEthernet0/8
!
interface FastEthernet0/9
!
interface FastEthernet0/10
!
interface FastEthernet0/11
!
interface FastEthernet0/12
!
interface FastEthernet0/13
!
interface FastEthernet0/14
!
interface FastEthernet0/15
!
interface FastEthernet0/16
!
interface FastEthernet0/17
!
interface FastEthernet0/18
!
interface FastEthernet0/19
!
interface FastEthernet0/20
!
interface FastEthernet0/21
!
interface FastEthernet0/22
!
interface FastEthernet0/23
!
interface FastEthernet0/24
!
interface GigabitEthernet0/1
 description "Vers S2-RT-01 (G0/0)"
 switchport mode trunk
!
interface GigabitEthernet0/2
!
interface Vlan1
 no ip address
 shutdown
!
interface Vlan20
 description "SVI management"
 ip address 10.2.20.241 255.255.255.0
!
ip default-gateway 10.2.20.254
!
!
!
!
access-list 2 permit 10.1.20.0 0.0.0.255
access-list 2 permit 10.2.20.0 0.0.0.255
line con 0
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
````

