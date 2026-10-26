# Lab: Router-on-a-Stick Inter-VLAN Routing

## Objective
Configured Inter-VLAN routing using a Layer 3 router connected via a single physical trunk link to route traffic between VLAN 10 (SALES) and VLAN 20 (ENGINEERING) using IEEE 802.1Q encapsulation.

## Network Topology
![Topology Diagram](topology.png)

## Network Topology & IP Addressing Scheme

| Device Name | Interface | Assigned VLAN / Function | IP Address | Subnet Mask | Default Gateway |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **PC0** | FastEthernet0 | VLAN 10 (SALES) | 192.168.10.10 | 255.255.255.0 | 192.168.10.1 |
| **PC1** | FastEthernet0 | VLAN 10 (SALES) | 192.168.10.20 | 255.255.255.0 | 192.168.10.1 |
| **PC2** | FastEthernet0 | VLAN 20 (ENGINEERING) | 192.168.20.30 | 255.255.255.0 | 192.168.20.1 |
| **PC3** | FastEthernet0 | VLAN 20 (ENGINEERING) | 192.168.20.40 | 255.255.255.0 | 192.168.20.1 |
| **MAIN-SW** | Fa0/1 - Fa0/2 | Access Ports (VLAN 10) | Unassigned | Unassigned | N/A |
| **MAIN-SW** | Fa0/3 - Fa0/4 | Access Ports (VLAN 20) | Unassigned | Unassigned | N/A |
| **MAIN-SW** | Gig0/1 | Trunk Link to Router | Unassigned | Unassigned | N/A |
| **MAIN-RTR**| Gig0/0.10 | Subinterface (VLAN 10 Gateway) | 192.168.10.1 | 255.255.255.0 | N/A |
| **MAIN-RTR**| Gig0/0.20 | Subinterface (VLAN 20 Gateway) | 192.168.20.1 | 255.255.255.0 | N/A |

Network layout, port mapping, and IP subnet allocation for the multi-VLAN routed environment.

## Configuration Snippets

### Phase 1: Switch Configuration (MAIN-SW)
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
exit

interface gigabitEthernet 0/1
 switchport mode trunk
 no shutdown
end
```
Creating VLAN databases, binding access ports to respective departments, and forcing port Gig0/1 into trunk mode to carry multiple tagged VLAN streams.

### Phase 2: Router Configuration (MAIN-RTR)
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
Activating physical port Gig0/0 and provisioning 802.1Q subinterfaces to act as default gateways for VLANs 10 and 20.

## Verification & Testing

### 1. Check Router Subinterface Status
```text
MAIN-RTR# show ip int brief
```
Output:
```text
Interface              IP-Address      OK? Method Status                Protocol
GigabitEthernet0/0     unassigned      YES unset  up                    up
GigabitEthernet0/0.10  192.168.10.1    YES manual up                    up
GigabitEthernet0/0.20  192.168.20.1    YES manual up                    up
```
Verification table showing physical interface and logical subinterfaces in an up/up state.

### 2. End-to-End Inter-VLAN Ping Test
Pinged from PC0 (VLAN 10, IP: `192.168.10.10`) to PC2 (VLAN 20, IP: `192.168.20.30`):
```text
C:\> ping 192.168.20.30
```
Output:
```text
Pinging 192.168.20.30 with 32 bytes of data:

Request timed out.
Reply from 192.168.20.30: bytes=32 time<1ms TTL=127
Reply from 192.168.20.30: bytes=32 time<1ms TTL=127
Reply from 192.168.20.30: bytes=32 time<1ms TTL=127

Ping statistics for 192.168.20.30:
    Packets: Sent = 4, Received = 3, Lost = 1 (25% loss),
```
Successful ICMP echo replies verifying that packets successfully traversed the switch, crossed the 802.1Q trunk, routed through the gateway, and reached the alternate VLAN subnet.

## What I Learned
- Router-on-a-stick uses one physical router link split into 802.1Q subinterfaces. Each subinterface is the default gateway for one VLAN.
- The switch port facing the router has to be a trunk, and the subinterface VLAN ID has to match the VLAN configured on the switch.
- The first ping to a new subnet can time out while ARP resolves. I learned to check the second and third replies before assuming the route is broken.

### Issues I Hit
- The first ping to PC2 timed out while the router resolved the destination MAC address. The remaining three replies succeeded, so the route was working; the timeout was ARP, not a routing failure.
