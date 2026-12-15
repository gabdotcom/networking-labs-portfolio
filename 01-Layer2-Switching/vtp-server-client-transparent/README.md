# Lab: VTP Server, Client, and Transparent Modes

## Objective
Configured VTP version 2 across three Cisco 2960 switches to compare server, client, and transparent behavior. SW1 is the server and owns VLANs 10, 20, and 30. SW2 is a client and learns those VLANs over a trunk. SW3 is transparent and keeps VLAN 40 local. The lab shows the difference between a synchronized VLAN database and a switch that forwards VTP advertisements without accepting them.

## Network Topology
![Topology Diagram](topology.png)

| Device Name | Packet Tracer Label | VTP Mode | Interface | Connects To | Link Type |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **SW1** | MAIN SERVER | Server | Gig0/1 | SW2 Gig0/1 | 802.1Q trunk |
| **SW2** | CLIENT | Client | Gig0/1 | SW1 Gig0/1 | 802.1Q trunk |
| **SW2** | CLIENT | Client | Gig0/2 | SW3 Gig0/1 | 802.1Q trunk |
| **SW3** | TRANSPARENT | Transparent | Gig0/1 | SW2 Gig0/2 | 802.1Q trunk |

Three switches connected in a line. No router or hosts are used; the lab focuses on VLAN database propagation.

## VTP Design

| Setting | Value |
| :--- | :--- |
| VTP domain | `ENTERPRISE` |
| VTP version | 2 |
| VTP password | `Cisco123` (lab only) |
| SW1 mode | Server |
| SW2 mode | Client |
| SW3 mode | Transparent |

VTP advertisements are sent on VLAN 1. The trunk allowed VLAN list is left at the default (1-1005) so the advertisements are not pruned. No IP addressing is required.

## VLAN Plan

| VLAN ID | Name | Created On | SW1 | SW2 | SW3 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 10 | SALES | SW1 | Present | Learned | Not synchronized |
| 20 | ENGINEERING | SW1 | Present | Learned | Not synchronized |
| 30 | GUEST | SW1 | Present | Learned | Not synchronized |
| 40 | LOCAL-ONLY | SW3 | Not present | Not present | Present |

SW2 learns VLANs 10-30 because it is a client in the same VTP domain. SW3 does not install those VLANs because transparent mode does not synchronize its VLAN database. VLAN 40 is created locally on SW3 and is not advertised.

## Real-World Context
VTP reduces repetitive VLAN creation, but it also carries risk. A server with a higher configuration revision can overwrite the VLAN database of other switches in the domain. Transparent mode is useful at the edge or in change-controlled environments because the switch forwards advertisements but keeps its local VLAN database.

A VTP client cannot create or delete VLANs. All VLAN changes must be made on the server. The VTP password in this lab is lab-only and should not be reused in production.

## Configuration Snippets

### Phase 1: SW1 (VTP Server)
```text
enable
configure terminal

hostname SW1

vtp mode server
vtp domain ENTERPRISE
vtp version 2
vtp password Cisco123

vlan 10
 name SALES
vlan 20
 name ENGINEERING
vlan 30
 name GUEST
exit

interface gigabitEthernet 0/1
 switchport mode trunk
 no shutdown
end
```
SW1 is the source of the VLAN database and the only switch that creates VLANs 10-30.

### Phase 2: SW2 (VTP Client)
```text
enable
configure terminal

hostname SW2

vtp mode client
vtp domain ENTERPRISE
vtp version 2
vtp password Cisco123

interface range gigabitEthernet 0/1 - 2
 switchport mode trunk
 no shutdown
end
```
SW2 is placed in client mode before it joins the domain. It has no local VLANs to advertise and learns the database from SW1.

### Phase 3: SW3 (VTP Transparent)
```text
enable
configure terminal

hostname SW3

vtp mode transparent
vtp domain ENTERPRISE
vtp version 2
vtp password Cisco123

vlan 40
 name LOCAL-ONLY
exit

interface gigabitEthernet 0/1
 switchport mode trunk
 no shutdown
end
```
SW3 is placed in transparent mode before VLAN 40 is created. That keeps VLAN 40 out of the VTP domain while still allowing VTP advertisements to cross the trunk.

## Verification & Testing
The build completed without errors. The checks below confirm that the VLAN database propagated to the client and stayed local on the transparent switch.

### 1. VTP Status
```text
SW1# show vtp status
SW2# show vtp status
SW3# show vtp status
```

| Check | SW1 | SW2 | SW3 |
| :--- | :--- | :--- | :--- |
| VTP domain | `ENTERPRISE` | `ENTERPRISE` | `ENTERPRISE` |
| VTP version | 2 | 2 | 2 |
| VTP mode | Server | Client | Transparent |
| Configuration revision | Increased after VLAN changes | Matched SW1 after synchronization | Did not adopt SW1's revision |

All three switches agreed on the domain and version, and each switch reported the correct VTP mode.

### 2. VLAN Database
```text
SW1# show vlan brief
SW2# show vlan brief
SW3# show vlan brief
```

| Switch | Observed VLANs |
| :--- | :--- |
| **SW1** | 1, 10 SALES, 20 ENGINEERING, 30 GUEST, 1002-1005 |
| **SW2** | 1, 10 SALES, 20 ENGINEERING, 30 GUEST, 1002-1005 |
| **SW3** | 1, 40 LOCAL-ONLY, 1002-1005 |

SW2's VLAN names matched SW1. SW3 did not list VLANs 10-30, and SW1 and SW2 did not list VLAN 40.

### 3. Trunk Links
```text
SW1# show interfaces trunk
SW2# show interfaces trunk
SW3# show interfaces trunk
```

| Switch | Trunk Ports | Observed Active VLANs |
| :--- | :--- | :--- |
| **SW1** | Gig0/1 | 1, 10, 20, 30 |
| **SW2** | Gig0/1, Gig0/2 | 1, 10, 20, 30 |
| **SW3** | Gig0/1 | 1, 40 |

All trunk ports showed `trunking`, `802.1q`, native VLAN 1, and allowed VLANs 1-1005. The active VLAN list differed because SW3 had a different local VLAN database.

### 4. Client Mode Restriction
Attempted to create a VLAN on SW2:

```text
SW2(config)# vlan 50
```

The switch rejected the command because a VTP client cannot modify the VLAN database. This confirmed that SW2 depends on SW1 for VLAN changes.

### 5. Transparent Mode Isolation
Created VLAN 50 TEST on SW3 and checked `show vlan brief` on SW1 and SW2. VLAN 50 appeared only on SW3. VTP advertisements still crossed the trunk, but SW3 did not advertise its local VLANs. The test VLAN was removed afterward with `no vlan 50`.

## What I Learned
- VTP synchronized VLAN definitions, not port assignments. SW2 learned VLANs 10-30, but access ports still had to be assigned manually on every switch.
- A VTP client could not create VLANs. It depended on SW1 for all VLAN changes.
- Transparent mode did not synchronize. SW3 kept VLAN 40 and did not install VLANs 10-30.
- VTP advertisements used VLAN 1. Leaving the trunk allowed list at the default avoided pruning VTP messages.
- Configuration revision numbers are the dangerous part of VTP. A server with a higher revision can overwrite other switches, so a new switch should be checked before it joins an existing domain.
- The order mattered. SW3 was placed in transparent mode before VLAN 40 was created, so the VLAN stayed local.

## Verification Checklist
- [x] VTP domain `ENTERPRISE` and version 2 matched on all three switches
- [x] SW1 operated as the VTP server
- [x] SW2 operated as the VTP client and learned VLANs 10-30
- [x] SW3 operated as VTP transparent and kept VLAN 40 local
- [x] Both inter-switch links were trunking
- [x] SW2 rejected local VLAN creation
- [x] VLAN 50 created on SW3 did not propagate to SW1 or SW2
