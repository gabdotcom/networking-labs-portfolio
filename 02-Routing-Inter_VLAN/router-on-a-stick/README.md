# Lab: Router-on-a-Stick Inter-VLAN Routing

## Objective
Configured inter-VLAN routing between VLAN 10 (SALES) and VLAN 20 (ENGINEERING) with a router using 802.1Q subinterfaces on one trunk link.

## Topology
![Topology Diagram](topology.png)

| Device | Interface | VLAN / Role | IP Address (/24) | Default Gateway |
| :--- | :--- | :--- | :--- | :--- |
| PC0, PC1 | Fa0 | VLAN 10 SALES | 192.168.10.10, .20 | 192.168.10.1 |
| PC2, PC3 | Fa0 | VLAN 20 ENGINEERING | 192.168.20.30, .40 | 192.168.20.1 |
| MAIN-SW | Fa0/1-2 | Access, VLAN 10 | - | - |
| MAIN-SW | Fa0/3-4 | Access, VLAN 20 | - | - |
| MAIN-SW | Gig0/1 | Trunk to router | - | - |
| MAIN-RTR | Gig0/0.10 | VLAN 10 gateway | 192.168.10.1 | - |
| MAIN-RTR | Gig0/0.20 | VLAN 20 gateway | 192.168.20.1 | - |

## Configuration
Full configurations: [configs.txt](configs.txt)

```text
! MAIN-SW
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

The switch port facing the router is a trunk. Each subinterface is the default gateway for one VLAN.

## Verification
`show ip interface brief` showed Gig0/0, Gig0/0.10, and Gig0/0.20 up/up.

PC0 (VLAN 10) pinged PC2 (VLAN 20):

```text
Request timed out.
Reply from 192.168.20.30: bytes=32 time<1ms TTL=127
Reply from 192.168.20.30: bytes=32 time<1ms TTL=127
Reply from 192.168.20.30: bytes=32 time<1ms TTL=127

Packets: Sent = 4, Received = 3, Lost = 1 (25% loss)
```

The first ping timed out while ARP resolved. The next three replies confirmed inter-VLAN routing.

## What I Learned
- Router-on-a-stick uses one physical link with multiple 802.1Q subinterfaces, each acting as a VLAN gateway.
- The switch port must be a trunk, and the subinterface VLAN ID must match the switch VLAN.
- A first ping can time out while ARP resolves. Check the later replies before assuming the route is broken.

### Issues I Hit
- The first ping to PC2 timed out during ARP resolution. The next three replies succeeded, so the timeout was ARP, not a routing failure.
