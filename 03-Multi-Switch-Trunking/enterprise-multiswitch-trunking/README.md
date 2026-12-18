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

## Design
Both inter-switch links and the router link are 802.1Q trunks. On MAIN-SW, Gig0/1 connects to MAIN-RTR and Gig0/2 connects to SUB-SW. SUB-SW uses Gig0/1 back to MAIN-SW. The router uses one physical link with two subinterfaces for the VLAN gateways.

Full configurations: [configs.txt](configs.txt)

## Verification

### Trunk links
| Switch | Port | Status | Encapsulation | Native VLAN | Allowed VLANs | Active VLANs |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| MAIN-SW | Gig0/1 | trunking | 802.1q | 1 | 1-1005 | 1, 10, 20 |
| MAIN-SW | Gig0/2 | trunking | 802.1q | 1 | 1-1005 | 1, 10, 20 |

SUB-SW showed Gig0/1 trunking with VLANs 1, 10, and 20 active.

### VLAN assignment
`show vlan brief` on MAIN-SW showed VLAN 10 SALES with Fa0/1 and Fa0/2, and VLAN 20 ENGINEERING with Fa0/3 and Fa0/4. SUB-SW used the same port plan. Unused ports stayed in VLAN 1. On SUB-SW, Gig0/2 appeared in VLAN 1 because only Gig0/1 was configured as the trunk.

### Same-VLAN ping across switches
PC0 (VLAN 10) pinged PC4 (VLAN 10):

```text
Reply from 192.168.10.30: bytes=32 time<1ms TTL=128
Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)
```

TTL 128 showed the traffic stayed at Layer 2 across the trunk.

### Inter-VLAN ping across switches
PC0 (VLAN 10) pinged PC7 (VLAN 20):

```text
Request timed out.
Reply from 192.168.20.40: bytes=32 time<1ms TTL=127
Packets: Sent = 4, Received = 3, Lost = 1 (25% loss)
```

TTL 127 showed one routed hop. The first timeout was ARP.

## What I Learned
- Both ends of an inter-switch link must be trunks. `show interfaces trunk` confirmed the link state on each side.
- Unused ports stay in VLAN 1. On SUB-SW, Gig0/2 appeared in VLAN 1 because only Gig0/1 was the trunk.
- TTL showed the path: 128 for Layer 2 switching and 127 for one routed hop.
- The first inter-VLAN ping timed out while ARP resolved. The next three replies confirmed the route worked.
