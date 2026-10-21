# Lab: Enterprise Multi-Switch Inter-VLAN Routing & Trunking

## 🎯 Objective
Designed and deployed a scalable, multi-switch enterprise network where multiple departments (Sales and Engineering) span across different physical switches, utilizing IEEE 802.1Q inter-switch trunking and Router-on-a-Stick routing.

## 🖧 Network Topology
![Topology Diagram](topology.png)

## 🖧 Network Topology & IP Addressing Scheme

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

*Caption: Multi-switch enterprise topology mapping port allocations, inter-switch trunk links, and IP subnets.*

## ⚙️ Configuration Snippets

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
*Caption: Creating VLAN databases, binding access ports to local PCs, and enabling trunking on router and Switch 2 uplinks.*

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
*Caption: Provisioning identical VLAN databases on Switch 2 and establishing an inter-switch trunk back to Switch 1.*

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
*Caption: Configuring physical port activation and 802.1Q subinterfaces to act as default gateways for VLANs 10 and 20.*

## ✅ Verification & Testing

### 1. Intra-VLAN Cross-Switch Communication (VLAN 10)
Pinged from PC0 (MAIN-SW) to PC4 (SUB-SW):
```text
C:\> ping 192.168.10.30
```
**Expected Output:**
```text
Reply from 192.168.10.30: bytes=32 time<1ms TTL=128
Reply from 192.168.10.30: bytes=32 time<1ms TTL=128
Reply from 192.168.10.30: bytes=32 time<1ms TTL=128
Reply from 192.168.10.30: bytes=32 time<1ms TTL=128

Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)
```
*Caption: Successful 0% packet loss test proving that VLAN 10 traffic successfully traverses across physical switches via the inter-switch trunk.*

### 2. Inter-VLAN Routing Across Switches
Pinged from PC0 (MAIN-SW in VLAN 10) to PC7 (SUB-SW in VLAN 20):
```text
C:\> ping 192.168.20.40
```
**Expected Output:**
```text
Request timed out.
Reply from 192.168.20.40: bytes=32 time<1ms TTL=127
Reply from 192.168.20.40: bytes=32 time<1ms TTL=127
Reply from 192.168.20.40: bytes=32 time<1ms TTL=127

Packets: Sent = 4, Received = 3, Lost = 1 (25% loss)
```
*Caption: Successful inter-VLAN routing test showing packets traversing switches, crossing trunks, and routing through the gateway to reach the alternate subnet.*