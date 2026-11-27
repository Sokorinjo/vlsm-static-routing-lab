## Project Overview
This lab demonstrates the design, implementation, and verification of an optimal **Variable Length Subnet Mask (VLSM)** addressing scheme and **IPv4 static routing** across four Local Area Networks (LANs) and a point-to-point WAN link using the `192.168.5.0/24` address space.

### Network Topology
![Network Topology](topology/VSLM%20diagram.drawio.png)

---

## VLSM Subnetting Breakdown
Subnets were allocated from largest to smallest host requirement to eliminate wasted address space and prevent overlaps:

| Segment | Hosts Needed | Block Size | Prefix / Subnet Mask | Network Address | Usable Host Range | Broadcast Address |
| :--- | :---: | :---: | :--- | :--- | :--- | :--- |
| **LAN 2** | 64 | 128 | `/25` (`255.255.255.128`) | `192.168.5.0` | `192.168.5.1 – 192.168.5.126` | `192.168.5.127` |
| **LAN 1** | 45 | 64 | `/26` (`255.255.255.192`) | `192.168.5.128` | `192.168.5.129 – 192.168.5.190` | `192.168.5.191` |
| **LAN 3** | 14 | 16 | `/28` (`255.255.255.240`) | `192.168.5.192` | `192.168.5.193 – 192.168.5.206` | `192.168.5.207` |
| **LAN 4** | 9 | 16 | `/28` (`255.255.255.240`) | `192.168.5.208` | `192.168.5.209 – 192.168.5.222` | `192.168.5.223` |
| **WAN Link** | 2 | 4 | `/30` (`255.255.255.252`) | `192.168.5.224` | `192.168.5.225 – 192.168.5.226` | `192.168.5.227` |

---

## Device Addressing Table

| Device | Interface | IP Address | Subnet Mask | Default Gateway | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **R1** | `GigabitEthernet0/0` | `192.168.5.190` | `255.255.255.192` | N/A | LAN 1 Default Gateway |
| **R1** | `GigabitEthernet0/1` | `192.168.5.126` | `255.255.255.128` | N/A | LAN 2 Default Gateway |
| **R1** | `GigabitEthernet0/0/0` | `192.168.5.225` | `255.255.255.252` | N/A | WAN Link to R2 |
| **R2** | `GigabitEthernet0/0` | `192.168.5.206` | `255.255.255.240` | N/A | LAN 3 Default Gateway |
| **R2** | `GigabitEthernet0/1` | `192.168.5.222` | `255.255.255.240` | N/A | LAN 4 Default Gateway |
| **R2** | `GigabitEthernet0/0/0` | `192.168.5.226` | `255.255.255.252` | N/A | WAN Link to R1 |
| **PC1** | `FastEthernet0` | `192.168.5.129` | `255.255.255.192` | `192.168.5.190` | LAN 1 Host |
| **PC2** | `FastEthernet0` | `192.168.5.1` | `255.255.255.128` | `192.168.5.126` | LAN 2 Host |
| **PC3** | `FastEthernet0` | `192.168.5.193` | `255.255.255.240` | `192.168.5.206` | LAN 3 Host |
| **PC4** | `FastEthernet0` | `192.168.5.209` | `255.255.255.240` | `192.168.5.222` | LAN 4 Host |

---

## Router Configurations

### R1 Configuration
```ios
!
version 15.1
no service timestamps log datetime msec
no service timestamps debug datetime msec
no service password-encryption
!
hostname R1
!
!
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
!
license udi pid CISCO2911/K9 sn FTX1524EEF7-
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
!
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
 description ## to SW1 ##
 ip address 192.168.5.190 255.255.255.192
 duplex auto
 speed auto
!
interface GigabitEthernet0/1
 description ## to SW2 ##
 ip address 192.168.5.126 255.255.255.128
 duplex auto
 speed auto
!
interface GigabitEthernet0/2
 no ip address
 duplex auto
 speed auto
 shutdown
!
interface GigabitEthernet0/0/0
 description ## to R2 ##
 ip address 192.168.5.225 255.255.255.252
!
interface Vlan1
 no ip address
 shutdown
!
ip classless
ip route 192.168.5.208 255.255.255.240 192.168.5.226 
ip route 192.168.5.192 255.255.255.240 192.168.5.226 
!
ip flow-export version 9
!
!
!
no cdp run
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
 login
!
!
!
end
```

### R2 Configuration
```ios
!
version 15.1
no service timestamps log datetime msec
no service timestamps debug datetime msec
no service password-encryption
!
hostname R2
!
!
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
!
license udi pid CISCO2911/K9 sn FTX1524ERKC-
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
!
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
 description ## to SW3 ##
 ip address 192.168.5.206 255.255.255.240
 duplex auto
 speed auto
!
interface GigabitEthernet0/1
 description ## to SW4 ##
 ip address 192.168.5.222 255.255.255.240
 duplex auto
 speed auto
!
interface GigabitEthernet0/2
 no ip address
 duplex auto
 speed auto
 shutdown
!
interface GigabitEthernet0/0/0
 description ## to R1 ##
 ip address 192.168.5.226 255.255.255.252
!
interface Vlan1
 no ip address
 shutdown
!
ip classless
ip route 192.168.5.128 255.255.255.192 192.168.5.225 
ip route 192.168.5.0 255.255.255.128 192.168.5.225 
ip route 192.168.5.128 255.255.255.192 192.168.5.255 
ip route 192.168.5.0 255.255.255.128 192.168.5.255 
!
ip flow-export version 9
!
!
!
no cdp run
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
 login
!
!
!
end
```

---

## Troubleshooting & Lessons Learned
* **Next-Hop Reachability Requirement:** During configuration, R2's static route did not install into the routing table (`show ip route`) because `GigabitEthernet0/0/0` had an initial IP typo (`102.168.5.226/30` instead of `192.168.5.226/30`). Correcting the interface IP made next-hop `192.168.5.225` reachable and immediately activated the static route.
* **Mask Precision:** Verified that static routes on R1 matched the exact `/28` (`255.255.255.240`) masks configured on R2's LAN interfaces rather than `/30` masks.

---

## Verification
End-to-end reachability was verified using `show ip route` on both routers and ICMP `ping` tests across all subnets:
* **PC1 (`192.168.5.129`) $\leftrightarrow$ PC3 (`192.168.5.193`):** Success
* **PC1 (`192.168.5.129`) $\leftrightarrow$ PC4 (`192.168.5.209`):** Success
* **PC2 (`192.168.5.1`) $\leftrightarrow$ PC3 (`192.168.5.193`):** Success
* **PC2 (`192.168.5.1`) $\leftrightarrow$ PC4 (`192.168.5.209`):** Success
