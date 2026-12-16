# Lab: VLAN and Trunk Troubleshooting

## Objective
Built a two-switch VLAN and trunk baseline, then diagnosed four Layer 2 faults: a trunk configured as access, a VLAN removed from the allowed list, a native VLAN mismatch, and a VLAN deleted on one switch. No router was used. Builds on the multi-switch trunking and VTP labs.

## Topology
![Topology Diagram](topology.png)

| Device | Interface | Connects To | Role |
| :--- | :--- | :--- | :--- |
| SW1 | Gig0/1 | SW2 Gig0/1 | 802.1Q trunk |
| SW1 | Fa0/1 | PC0 | Access, VLAN 10 |
| SW1 | Fa0/2 | PC1 | Access, VLAN 20 |
| SW2 | Gig0/1 | SW1 Gig0/1 | 802.1Q trunk |
| SW2 | Fa0/1 | PC2 | Access, VLAN 10 |
| SW2 | Fa0/2 | PC3 | Access, VLAN 20 |

The trunk used native VLAN 99 and allowed VLANs 10, 20, and 99 on both ends.

## VLAN and Addressing Plan
| Device | VLAN | IP Address | Subnet Mask | Default Gateway |
| :--- | :--- | :--- | :--- | :--- |
| PC0 | 10 SALES | 192.168.10.10 | 255.255.255.0 | - |
| PC2 | 10 SALES | 192.168.10.20 | 255.255.255.0 | - |
| PC1 | 20 ENGINEERING | 192.168.20.10 | 255.255.255.0 | - |
| PC3 | 20 ENGINEERING | 192.168.20.20 | 255.255.255.0 | - |
| SW1 SVI | 99 NATIVE-MGMT | 192.168.99.1 | 255.255.255.0 | - |
| SW2 SVI | 99 NATIVE-MGMT | 192.168.99.2 | 255.255.255.0 | - |

No default gateway was configured. Same-VLAN pings were tested. VLAN 99 was both the native VLAN and management VLAN here to keep the lab small; production should use a separate unused native VLAN.

## Configuration
Full configurations: [configs.txt](configs.txt)

```text
! SW1 and SW2 trunk
interface gigabitEthernet 0/1
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 10,20,99

! SW1 management SVI
interface vlan 99
 ip address 192.168.99.1 255.255.255.0

! SW2 management SVI
interface vlan 99
 ip address 192.168.99.2 255.255.255.0
```

On both switches, Fa0/1 was an access port in VLAN 10 and Fa0/2 was an access port in VLAN 20. The trunk carried only VLANs 10, 20, and 99.

## Verification

### Baseline
`show interfaces trunk` on both switches showed Gig0/1 trunking, native VLAN 99, and VLANs 10, 20, and 99 allowed and active. `show vlan brief` showed VLANs 10, 20, and 99 active, with Fa0/1 in VLAN 10 and Fa0/2 in VLAN 20.

| Test | Result |
| :--- | :--- |
| PC0 to PC2 (VLAN 10) | Passed |
| PC1 to PC3 (VLAN 20) | Passed |
| SW1 to SW2 SVI (VLAN 99) | Passed |
| PC0 to PC1 (VLAN 10 to VLAN 20) | Failed as expected, no router |

### Fault drills
Each fault was applied one at a time and fixed before the next drill.

| Drill | Fault | Symptom | Diagnostic | Fix |
| :--- | :--- | :--- | :--- | :--- |
| 1 | SW1 Gig0/1 set to access VLAN 10 | All cross-switch pings failed | `show interfaces trunk` no longer listed Gig0/1; `show interfaces gig0/1 switchport` showed access mode | Restored trunk mode, native VLAN 99, and allowed VLANs 10,20,99 |
| 2 | VLAN 20 removed from SW1 allowed list | VLAN 10 passed, VLAN 20 failed, SVI passed | `show interfaces trunk` on SW1 showed allowed VLANs 10,99; SW2 still allowed VLAN 20 | Added VLAN 20 back to the allowed list |
| 3 | SW2 native VLAN set to 1 | VLAN 10 and 20 passed, SVI ping failed | `show interfaces trunk` showed native VLAN 99 on SW1 and 1 on SW2 | Set SW2 native VLAN back to 99 |
| 4 | VLAN 20 deleted on SW2 | VLAN 10 passed, VLAN 20 failed, SVI passed | `show vlan brief` on SW2 had no VLAN 20; trunk active VLANs lacked 20; Fa0/2 was inactive | Recreated VLAN 20 and reassigned Fa0/2 |

### Combined challenge
VLAN 20 was removed from the SW1 allowed list and SW2 native VLAN was set to 1 at the same time. VLAN 10 passed, VLAN 20 failed, and the SVI ping failed. Both faults were found and fixed, and the baseline tests passed again.

## What I Learned
- A trunk must be configured on both ends. One side in access mode breaks all tagged VLANs.
- The allowed VLAN list is checked at each end. A VLAN can be active locally but blocked by the other side.
- A native VLAN mismatch does not break tagged VLANs. It breaks untagged and native traffic and is a security risk.
- A VLAN must exist in the local VLAN database. Without VTP, deleting a VLAN on one switch only affects that switch.
- Start with the scope. One VLAN failing points to the allowed list or local VLAN, all VLANs failing points to the trunk, and only the native VLAN failing points to a native VLAN mismatch.
