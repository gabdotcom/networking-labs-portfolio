# Lab: VTP Server, Client, and Transparent Modes

## Objective
Configured VTP version 2 on three switches. SW1 is the server and owns VLANs 10, 20, and 30. SW2 is a client and learns them. SW3 is transparent and keeps VLAN 40 local.

## Topology
![Topology Diagram](topology.png)

| Device | Label | VTP Mode | Interface | Connects To |
| :--- | :--- | :--- | :--- | :--- |
| SW1 | MAIN SERVER | Server | Gig0/1 | SW2 Gig0/1 |
| SW2 | CLIENT | Client | Gig0/1 | SW1 Gig0/1 |
| SW2 | CLIENT | Client | Gig0/2 | SW3 Gig0/1 |
| SW3 | TRANSPARENT | Transparent | Gig0/1 | SW2 Gig0/2 |

All links are 802.1Q trunks. No router or hosts are used.

## VTP Design
| Setting | Value |
| :--- | :--- |
| Domain | `ENTERPRISE` |
| Version | 2 |
| Password | `Cisco123` (lab only) |
| SW1 mode | Server |
| SW2 mode | Client |
| SW3 mode | Transparent |

## VLAN Plan
| VLAN ID | Name | Created On | SW1 | SW2 | SW3 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 10 | SALES | SW1 | Present | Learned | Not synchronized |
| 20 | ENGINEERING | SW1 | Present | Learned | Not synchronized |
| 30 | GUEST | SW1 | Present | Learned | Not synchronized |
| 40 | LOCAL-ONLY | SW3 | Not present | Not present | Present |

## Configuration
Full configurations: [configs.txt](configs.txt)

```text
! SW1
vtp mode server
vtp domain ENTERPRISE
vtp version 2
vtp password Cisco123

! SW2
vtp mode client
vtp domain ENTERPRISE
vtp version 2
vtp password Cisco123

! SW3
vtp mode transparent
vtp domain ENTERPRISE
vtp version 2
vtp password Cisco123

vlan 40
 name LOCAL-ONLY
```

SW3 was placed in transparent mode before VLAN 40 was created, so VLAN 40 stayed local.

## Verification

### VTP status
| Check | SW1 | SW2 | SW3 |
| :--- | :--- | :--- | :--- |
| Domain | `ENTERPRISE` | `ENTERPRISE` | `ENTERPRISE` |
| Version | 2 | 2 | 2 |
| Mode | Server | Client | Transparent |

### VLAN database
| Switch | VLANs |
| :--- | :--- |
| **SW1** | 1, 10 SALES, 20 ENGINEERING, 30 GUEST, 1002-1005 |
| **SW2** | 1, 10 SALES, 20 ENGINEERING, 30 GUEST, 1002-1005 |
| **SW3** | 1, 40 LOCAL-ONLY, 1002-1005 |

SW2 matched SW1. SW3 did not install VLANs 10-30. SW1 and SW2 did not have VLAN 40.

### Trunks
| Switch | Trunk Ports | Active VLANs |
| :--- | :--- | :--- |
| **SW1** | Gig0/1 | 1, 10, 20, 30 |
| **SW2** | Gig0/1, Gig0/2 | 1, 10, 20, 30 |
| **SW3** | Gig0/1 | 1, 40 |

### Client restriction
Creating VLAN 50 on SW2 was rejected because VTP clients cannot modify the VLAN database.

### Transparent isolation
Creating VLAN 50 on SW3 did not add it to SW1 or SW2. The test VLAN was removed afterward.

## What I Learned
- VTP synchronizes VLAN definitions, not port assignments.
- A VTP client cannot create VLANs. Changes must be made on the server.
- Transparent mode keeps a local VLAN database and does not synchronize.
- VTP advertisements use VLAN 1, so VLAN 1 must stay allowed on the trunks.
- A server with a higher revision can overwrite other switches. Check a new switch before connecting it.
- SW3 had to be in transparent mode before VLAN 40 was created.
