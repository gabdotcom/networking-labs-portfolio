# Lab: STP Fundamentals

## Objective
Built a three-switch redundant Layer 2 topology with VLANs 10 and 20, observed the default spanning-tree election, set SW1 as root for VLAN 10 and SW2 as root for VLAN 20, and verified trunk failover. Builds on the multi-switch trunking and VLAN troubleshooting labs.

## Topology
![Topology Diagram](topology.png)

| Device | Interface | VLAN / Role | IP Address (/24) | Default Gateway |
| :--- | :--- | :--- | :--- | :--- |
| PC1 | Fa0 | VLAN 10 SALES | 192.168.10.10 | - |
| PC3 | Fa0 | VLAN 10 SALES | 192.168.10.20 | - |
| PC2 | Fa0 | VLAN 20 ENGINEERING | 192.168.20.10 | - |
| PC4 | Fa0 | VLAN 20 ENGINEERING | 192.168.20.20 | - |
| SW1 | Fa0/1 | Access, VLAN 10 | - | - |
| SW1 | Fa0/2 | Access, VLAN 20 | - | - |
| SW1 | Gig0/1 | Trunk to SW2 | - | - |
| SW1 | Gig0/2 | Trunk to SW3 | - | - |
| SW2 | Fa0/1 | Access, VLAN 10 | - | - |
| SW2 | Gig0/1 | Trunk to SW1 | - | - |
| SW2 | Gig0/2 | Trunk to SW3 | - | - |
| SW3 | Fa0/1 | Access, VLAN 20 | - | - |
| SW3 | Gig0/1 | Trunk to SW2 | - | - |
| SW3 | Gig0/2 | Trunk to SW1 | - | - |

All three switches are connected in a triangle. Each trunk uses native VLAN 99 and allows VLANs 10, 20, and 99. VLAN 99 has no hosts. No default gateway was configured.

## Configuration
Full configurations: [configs.txt](configs.txt)

```text
! Trunks on all three switches
interface range gigabitEthernet 0/1 - 2
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 10,20,99

! Per-VLAN root bridge
! SW1
spanning-tree vlan 10 root primary
spanning-tree vlan 20 root secondary

! SW2
spanning-tree vlan 20 root primary
spanning-tree vlan 10 root secondary
```

SW1 was the primary root for VLAN 10 and SW2 for VLAN 20. Each acted as the secondary root for the other VLAN. SW3 stayed at the default priority.

## Verification

### Baseline
`show vlan brief` and `show interfaces trunk` showed VLANs 10, 20, and 99 active and both Gig ports trunking with native VLAN 99 on all three switches.

| Test | Result |
| :--- | :--- |
| PC1 to PC3 (VLAN 10) | Passed |
| PC2 to PC4 (VLAN 20) | Passed |

### Root bridge per VLAN
Before tuning, `show spanning-tree root` showed the default election with all switches at priority 32768. After tuning:

| Check | Result |
| :--- | :--- |
| VLAN 10 root | SW1 (`This bridge is the root`) |
| VLAN 20 root | SW2 (`This bridge is the root`) |
| SW3 root port for VLAN 10 | Link to SW1 (Gig0/2) |
| SW3 root port for VLAN 20 | Link to SW2 (Gig0/1) |
| Blocked link | Different link blocked for each VLAN |

Each VLAN blocked a different link, so the two VLANs used different paths through the triangle.

### Failover
SW1 Gig0/1 was shut down. STP reconverged and both pings recovered through SW3. The previously blocked port for each VLAN moved to forwarding. After restoring Gig0/1, STP returned to the original tree and both pings still passed.

## What I Learned
- STP blocks one link in a triangle to prevent a loop while keeping a redundant path.
- PVST+ runs a separate spanning-tree instance per VLAN. Different root bridges per VLAN can balance traffic across different links.
- `root primary` sets the local priority to 24576 and `root secondary` sets it to 28672. The lower bridge ID wins the election.
- The root port leads to the root bridge. The alternate port is the one that would create a loop, so STP blocks it.
- When a trunk fails, STP reconverges and the blocked port moves to forwarding. Pings can fail briefly during convergence.
- Without STP, the triangle would form a Layer 2 loop and broadcast traffic would storm.
