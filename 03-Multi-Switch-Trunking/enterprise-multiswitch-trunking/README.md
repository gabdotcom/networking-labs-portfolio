# Lab: Multi-Switch Trunking and Inter-VLAN Routing

## Objective
Built a two-switch network with VLAN 10 (SALES) and VLAN 20 (ENGINEERING) spanning both switches. Access ports connect local PCs, an 802.1Q trunk carries both VLANs between switches, and a router-on-a-stick provides inter-VLAN gateways.

## Topology
![Topology Diagram](topology.png)

| Device | Interface | VLAN / Role | IP Address (/24) | Default Gateway |
| :--- | :--- | :--- | :--- | :--- |
| PC0, PC1 | Fa0 | VLAN 10 SALES | 192.168.10.10, .20 | 192.168.10.1 |
| PC2, PC3 | Fa0 | VLAN 20 ENGINEERING | 192.168.20.10, .20 | 192.168.20.1 |
| PC4, PC5 | Fa0 | VLAN 10 SALES | 192.168.10.30, .40 | 192.168.10.1 |
| PC6, PC7 | Fa0 | VLAN 20 ENGINEERING | 192.168.20.30, .40 | 192.168.20.1 |
| MAIN-SW | Fa0/1-2 | Access, VLAN 10 | - | - |
| MAIN-SW | Fa0/3-4 | Access, VLAN 20 | - | - |
| MAIN-SW | Gig0/1 | Trunk to router | - | - |
| MAIN-SW | Gig0/2 | Trunk to SUB-SW | - | - |
| SUB-SW | Fa0/1-2 | Access, VLAN 10 | - | - |
| SUB-SW | Fa0/3-4 | Access, VLAN 20 | - | - |
| SUB-SW | Gig0/1 | Trunk to MAIN-SW | - | - |
| MAIN-RTR | Gig0/0.10 | VLAN 10 gateway | 192.168.10.1 | - |
| MAIN-RTR | Gig0/0.20 | VLAN 20 gateway | 192.168.20.1 | - |

## Configuration
Full configurations: [configs.txt](configs.txt)

```text
! MAIN-SW
interface gigabitEthernet 0/1
 switchport mode trunk

interface gigabitEthernet 0/2
 switchport mode trunk

! SUB-SW
interface gigabitEthernet 0/1
 switchport mode trunk

! MAIN-RTR
interface gigabitEthernet 0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0

interface gigabitEthernet 0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
```

Both inter-switch links are 802.1Q trunks. The router uses one physical link with two subinterfaces for the VLAN gateways.

## Verification

### Trunk links
```text
MAIN-SW# show interfaces trunk
Port        Mode         Encapsulation  Status        Native vlan
Gig0/1      on           802.1q         trunking      1
Gig0/2      on           802.1q         trunking      1

Port        Vlans allowed on trunk
Gig0/1      1-1005
Gig0/2      1-1005

Port        Vlans allowed and active in management domain
Gig0/1      1,10,20
Gig0/2      1,10,20
```

SUB-SW showed Gig0/1 trunking with VLANs 1, 10, and 20 active.

### VLAN assignment
```text
MAIN-SW# show vlan brief
VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    Fa0/5, Fa0/6, Fa0/7, Fa0/8
                                                Fa0/9, Fa0/10, Fa0/11, Fa0/12
                                                Fa0/13, Fa0/14, Fa0/15, Fa0/16
                                                Fa0/17, Fa0/18, Fa0/19, Fa0/20
                                                Fa0/21, Fa0/22, Fa0/23, Fa0/24
10   SALES                            active    Fa0/1, Fa0/2
20   ENGINEERING                      active    Fa0/3, Fa0/4
1002 fddi-default                     active
1003 token-ring-default               active
1004 fddinet-default                  active
1005 trnet-default                    active
```

SUB-SW used the same VLAN plan. Its unused Gig0/2 stayed in VLAN 1 because only Gig0/1 was configured as the inter-switch trunk.

### Same-VLAN ping across switches
PC0 (VLAN 10) pinged PC4 (VLAN 10):

```text
Reply from 192.168.10.30: bytes=32 time<1ms TTL=128
Reply from 192.168.10.30: bytes=32 time<1ms TTL=128
Reply from 192.168.10.30: bytes=32 time<1ms TTL=128
Reply from 192.168.10.30: bytes=32 time<1ms TTL=128

Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)
```

TTL 128 showed the traffic stayed at Layer 2 across the trunk.

### Inter-VLAN ping across switches
PC0 (VLAN 10) pinged PC7 (VLAN 20):

```text
Request timed out.
Reply from 192.168.20.40: bytes=32 time<1ms TTL=127
Reply from 192.168.20.40: bytes=32 time<1ms TTL=127
Reply from 192.168.20.40: bytes=32 time<1ms TTL=127

Packets: Sent = 4, Received = 3, Lost = 1 (25% loss)
```

TTL 127 showed one routed hop. The first timeout was ARP.

## What I Learned
- Both ends of the inter-switch link must be trunks. `show interfaces trunk` confirmed the link state on each side.
- Unused ports stay in VLAN 1. On SUB-SW, Gig0/2 appeared in VLAN 1 because only Gig0/1 was the trunk.
- TTL showed the path: 128 for Layer 2 switching, 127 for one routed hop.

### Issues I Hit
- The first inter-VLAN ping timed out while ARP resolved. The next three replies succeeded, so the route was working. I used the TTL values to confirm the path.
