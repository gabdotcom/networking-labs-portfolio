# Lab: Enterprise Multi-Switch Inter-VLAN Routing & Trunking

## Objective
Designed and deployed a scalable, multi-switch enterprise network where multiple departments (Sales and Engineering) span across different physical switches, utilizing IEEE 802.1Q inter-switch trunking and Router-on-a-Stick routing.

## Network Topology
![Topology Diagram](topology.png)

## Network Topology & IP Addressing Scheme

| Device Name | Interface | Assigned VLAN / Function | IP Address | Subnet Mask | Default Gateway |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **PC0 (MAIN-SW)** | Fa0/1 | VLAN 10 (SALES) | 192.168.10.10 | 255.255.255.0 | 192.168.10.1 |
| **PC1 (MAIN-SW)** | Fa0/2 | VLAN 10 (SALES) | 192.168.10.20 | 255.255.255.0 | 192.168.10.1 |
| **PC2 (MAIN-SW)** | Fa0/3 | VLAN 20 (ENGINEERING) | 192.168.20.10 | 255.255.255.0 | 192.168.20.1 |
| **PC3 (MAIN-SW)** | Fa0/4 | VLAN 20 (ENGINEERING) | 192.168.20.20 | 255.255.255.0 | 192.168.20.1 |
| **PC4 (SUB-SW)** | Fa0/1 | VLAN 10 (SALES) | 192.168.10.30 | 255.255.255.0 | 192.168.10.1 |
| **PC5 (SUB-SW)** | Fa0/2 | VLAN 10 (SALES) | 192.168.10.40 | 255.255.255.0 | 192.168.10.1 |
| **PC6 (SUB-SW)** | Fa0/3 | VLAN 20 (ENGINEERING) | 192.168.20.30 | 255.255.255.0 | 192.168.20.1 |
| **PC7 (SUB-SW)** | Fa0/4 | VLAN 20 (ENGINEERING) | 192.168.20.40 | 255.255.255.0 | 192.168.20.1 |
| **MAIN-SW** | Gig0/1 | Trunk Link to Router | Unassigned | Unassigned | N/A |
| **MAIN-SW** | Gig0/2 | Inter-Switch Trunk to SUB-SW | Unassigned | Unassigned | N/A |
| **SUB-SW** | Gig0/1 | Inter-Switch Trunk to MAIN-SW | Unassigned | Unassigned | N/A |
| **MAIN-RTR**| Gig0/0.10 | Subinterface (VLAN 10 Gateway) | 192.168.10.1 | 255.255.255.0 | N/A |
| **MAIN-RTR**| Gig0/0.20 | Subinterface (VLAN 20 Gateway) | 192.168.20.1 | 255.255.255.0 | N/A |

Multi-switch enterprise topology mapping port allocations, inter-switch trunk links, and IP subnets.

## Configuration Snippets

### Phase 1: Switch 1 Configuration (MAIN-SW)
```text
enable
configure terminal

vlan 10
 name SALES
vlan 20
 name ENGINEERING
exit

interface range fastEthernet 0/1 - 2
 switchport mode access
 switchport access vlan 10

interface range fastEthernet 0/3 - 4
 switchport mode access
 switchport access vlan 20

interface gigabitEthernet 0/1
 switchport mode trunk
 no shutdown

interface gigabitEthernet 0/2
 switchport mode trunk
 no shutdown
end
```
Creating VLAN databases, binding access ports to local PCs, and enabling trunking on router and Switch 2 uplinks.

### Phase 2: Switch 2 Configuration (SUB-SW)
```text
enable
configure terminal

vlan 10
 name SALES
vlan 20
 name ENGINEERING
exit

interface range fastEthernet 0/1 - 2
 switchport mode access
 switchport access vlan 10

interface range fastEthernet 0/3 - 4
 switchport mode access
 switchport access vlan 20

interface gigabitEthernet 0/1
 switchport mode trunk
 no shutdown
end
```
Provisioning identical VLAN databases on Switch 2 and establishing an inter-switch trunk back to Switch 1.

### Phase 3: Router Configuration (MAIN-RTR)
```text
enable
configure terminal

interface gigabitEthernet 0/0
 no shutdown
exit

interface gigabitEthernet 0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0

interface gigabitEthernet 0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
end
```
Configuring physical port activation and 802.1Q subinterfaces to act as default gateways for VLANs 10 and 20.

## Verification & Testing

### 1. Trunk Link Verification (MAIN-SW)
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

Port        Vlans in spanning tree forwarding state and not pruned
Gig0/1      1,10,20
Gig0/2      1,10,20
```
Gig0/1 (router uplink) and Gig0/2 (inter-switch uplink) are both trunking and actively carrying VLANs 10 and 20.

### 2. Trunk Link Verification (SUB-SW)
```text
SUB-SW# show interfaces trunk
Port        Mode         Encapsulation  Status        Native vlan
Gig0/1      on           802.1q         trunking      1

Port        Vlans allowed on trunk
Gig0/1      1-1005

Port        Vlans allowed and active in management domain
Gig0/1      1,10,20

Port        Vlans in spanning tree forwarding state and not pruned
Gig0/1      1,10,20
```
The SUB-SW side of the inter-switch link is also trunking and forwarding VLANs 10 and 20, confirming both ends agree on the trunk.

### 3. VLAN Assignment Verification (MAIN-SW)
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
Local access ports are correctly bound to their VLANs (Fa0/1–2 → VLAN 10, Fa0/3–4 → VLAN 20). Trunk ports are not listed as access ports.

### 4. VLAN Assignment Verification (SUB-SW)
```text
SUB-SW# show vlan brief

VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    Fa0/5, Fa0/6, Fa0/7, Fa0/8
                                                Fa0/9, Fa0/10, Fa0/11, Fa0/12
                                                Fa0/13, Fa0/14, Fa0/15, Fa0/16
                                                Fa0/17, Fa0/18, Fa0/19, Fa0/20
                                                Fa0/21, Fa0/22, Fa0/23, Fa0/24
                                                Gig0/2
10   SALES                            active    Fa0/1, Fa0/2
20   ENGINEERING                      active    Fa0/3, Fa0/4
1002 fddi-default                     active
1003 token-ring-default               active
1004 fddinet-default                  active
1005 trnet-default                    active
```
Remote access ports match the same VLAN plan. Gig0/2 appears in VLAN 1 because it is an unused port left in the default VLAN — only Gig0/1 is configured as the trunk.

### 5. Intra-VLAN Cross-Switch Communication (VLAN 10)
Pinged from PC0 (MAIN-SW) to PC4 (SUB-SW):
```text
C:\> ping 192.168.10.30
```
Output:
```text
Reply from 192.168.10.30: bytes=32 time<1ms TTL=128
Reply from 192.168.10.30: bytes=32 time<1ms TTL=128
Reply from 192.168.10.30: bytes=32 time<1ms TTL=128
Reply from 192.168.10.30: bytes=32 time<1ms TTL=128

Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)
```
Successful 0% packet loss test proving that VLAN 10 traffic successfully traverses across physical switches via the inter-switch trunk.

### 6. Inter-VLAN Routing Across Switches
Pinged from PC0 (MAIN-SW in VLAN 10) to PC7 (SUB-SW in VLAN 20):
```text
C:\> ping 192.168.20.40
```
Output:
```text
Request timed out.
Reply from 192.168.20.40: bytes=32 time<1ms TTL=127
Reply from 192.168.20.40: bytes=32 time<1ms TTL=127
Reply from 192.168.20.40: bytes=32 time<1ms TTL=127

Packets: Sent = 4, Received = 3, Lost = 1 (25% loss)
```
Successful inter-VLAN routing test showing packets traversing switches, crossing trunks, and routing through the gateway to reach the alternate subnet. The first packet times out while the router resolves the destination MAC via ARP; the remaining three replies confirm end-to-end connectivity with TTL 127 (one routed hop).

## What I Learned
- Both ends of a trunk must agree on the trunk configuration. `show interfaces trunk` on each switch was the fastest way to confirm that.
- Unused ports stay in VLAN 1. On SUB-SW, Gig0/2 appeared in VLAN 1 because only Gig0/1 was configured as the trunk. That was expected, not a fault.
- Same-VLAN traffic crosses the trunk at Layer 2 with TTL 128. Cross-VLAN traffic goes up to the router and comes back with TTL 127, which made the routed path visible in the ping output.

### Issues I Hit
- The first inter-VLAN ping timed out while ARP resolved. The next three replies succeeded. I confirmed the path with the TTL values instead of treating the first timeout as a failure.
