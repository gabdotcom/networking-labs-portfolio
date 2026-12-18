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

## Design
The switch port facing the router is a trunk. The router uses two 802.1Q subinterfaces: Gig0/0.10 for VLAN 10 and Gig0/0.20 for VLAN 20. Each subinterface is the default gateway for its VLAN. On MAIN-SW, Fa0/1 and Fa0/2 are access ports in VLAN 10, and Fa0/3 and Fa0/4 are access ports in VLAN 20.

Full configurations: [configs.txt](configs.txt)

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
- The switch port has to be a trunk, and the subinterface VLAN ID has to match the VLAN ID on the switch.
- A first ping can time out while ARP resolves. Check the later replies before assuming the route is broken.
