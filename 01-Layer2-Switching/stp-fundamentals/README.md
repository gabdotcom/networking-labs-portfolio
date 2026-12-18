# Lab: STP Fundamentals

## Objective
Built a three-switch redundant Layer 2 topology with VLANs 10 and 20, observed the default spanning tree election, set SW1 as root for VLAN 10 and SW2 as root for VLAN 20, and tested trunk failover. Builds on the multi-switch trunking and VLAN troubleshooting labs.

## Topology
![Topology Diagram](topology.png)

| Device | Interface | Connects To | Role |
| :--- | :--- | :--- | :--- |
| SW1 | Fa0/1 | PC1 | Access, VLAN 10 |
| SW1 | Fa0/2 | PC2 | Access, VLAN 20 |
| SW1 | Gig0/1 | SW2 Gig0/1 | Trunk |
| SW1 | Gig0/2 | SW3 Gig0/2 | Trunk |
| SW2 | Fa0/1 | PC3 | Access, VLAN 10 |
| SW2 | Gig0/1 | SW1 Gig0/1 | Trunk |
| SW2 | Gig0/2 | SW3 Gig0/1 | Trunk |
| SW3 | Fa0/1 | PC4 | Access, VLAN 20 |
| SW3 | Gig0/1 | SW2 Gig0/2 | Trunk |
| SW3 | Gig0/2 | SW1 Gig0/2 | Trunk |

| Device | VLAN | IP Address | Subnet Mask | Default Gateway |
| :--- | :--- | :--- | :--- | :--- |
| PC1 | 10 SALES | 192.168.10.10 | 255.255.255.0 | - |
| PC3 | 10 SALES | 192.168.10.20 | 255.255.255.0 | - |
| PC2 | 20 ENGINEERING | 192.168.20.10 | 255.255.255.0 | - |
| PC4 | 20 ENGINEERING | 192.168.20.20 | 255.255.255.0 | - |

The three switches form a triangle. Every trunk uses native VLAN 99 and allows VLANs 10, 20, and 99. VLAN 99 has no hosts. No default gateway was configured.

## Design
SW1 is the primary root for VLAN 10 and secondary root for VLAN 20. SW2 is the primary root for VLAN 20 and secondary root for VLAN 10. SW3 stays at the default priority.

Full configurations: [configs.txt](configs.txt)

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
| Blocked link | A different link was blocked for each VLAN |

Each VLAN blocked a different link, so the two VLANs used different paths through the triangle.

### Failover
I shut down SW1 Gig0/1, the link to SW2. STP reconverged and both pings recovered through SW3. The previously blocked port for each VLAN moved to forwarding. After I restored Gig0/1, STP returned to the original tree and both pings still passed. No issues came up during the lab.

## What I Learned
- STP blocks one link in a triangle to prevent a loop while keeping a redundant path.
- PVST+ runs a separate spanning tree instance per VLAN. Different root bridges per VLAN can balance traffic across different links.
- `root primary` sets the local priority to 24576 and `root secondary` sets it to 28672. The lower bridge ID wins the election.
- The root port leads to the root bridge. The alternate port is the one that would create a loop, so STP blocks it.
- When a trunk fails, STP reconverges and moves the blocked port to forwarding. Pings can fail briefly during convergence.
- Without STP, the triangle would form a Layer 2 loop and broadcast traffic would storm.
