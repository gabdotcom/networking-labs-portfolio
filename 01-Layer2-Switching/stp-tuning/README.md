# Lab: STP Tuning

## Objective
Set explicit per-VLAN bridge priorities on a three-switch redundant topology, checked that the root and port roles matched the plan, and added PortFast and BPDU Guard to the access ports. Tested BPDU Guard by connecting a temporary switch to an edge port. Builds on the STP Fundamentals lab.

## Topology
![Topology Diagram](topology.png)

| Device | Interface | Connects To | Role |
| :--- | :--- | :--- | :--- |
| SW1 | Fa0/1 | PC1 | Access, VLAN 10, PortFast + BPDU Guard |
| SW1 | Fa0/2 | PC2 | Access, VLAN 20, PortFast + BPDU Guard |
| SW1 | Gig0/1 | SW2 Gig0/1 | Trunk |
| SW1 | Gig0/2 | SW3 Gig0/2 | Trunk |
| SW2 | Fa0/1 | PC3 | Access, VLAN 10, PortFast + BPDU Guard |
| SW2 | Gig0/1 | SW1 Gig0/1 | Trunk |
| SW2 | Gig0/2 | SW3 Gig0/1 | Trunk |
| SW3 | Fa0/1 | PC4 | Access, VLAN 20, PortFast + BPDU Guard |
| SW3 | Fa0/2 | Spare test port | Access, VLAN 20, PortFast + BPDU Guard |
| SW3 | Gig0/1 | SW2 Gig0/2 | Trunk |
| SW3 | Gig0/2 | SW1 Gig0/2 | Trunk |

| Device | VLAN | IP Address | Subnet Mask | Default Gateway |
| :--- | :--- | :--- | :--- | :--- |
| PC1 | 10 SALES | 192.168.10.10 | 255.255.255.0 | - |
| PC3 | 10 SALES | 192.168.10.20 | 255.255.255.0 | - |
| PC2 | 20 ENGINEERING | 192.168.20.10 | 255.255.255.0 | - |
| PC4 | 20 ENGINEERING | 192.168.20.20 | 255.255.255.0 | - |

The three switches form a triangle. Every trunk uses native VLAN 99 and allows VLANs 10, 20, and 99. VLAN 99 has no hosts. No default gateway was configured.

SW3 Fa0/2 was used for the BPDU Guard test. A temporary unconfigured 2960 (SW4) connected to it during the test and is not shown in the topology.

## Design
SW1 is the primary root for VLAN 10 (priority 4096) and secondary root for VLAN 20 (priority 8192). SW2 is the primary root for VLAN 20 (priority 4096) and secondary root for VLAN 10 (priority 8192). SW3 stays at the default priority of 32768.

All access ports use PortFast and BPDU Guard. Neither command was configured on the trunk ports.

Full configurations: [configs.txt](configs.txt)

## Verification

### Baseline
`show vlan brief` and `show interfaces trunk` showed VLANs 10, 20, and 99 active and both Gig ports trunking with native VLAN 99 on all three switches.

| Test | Result |
| :--- | :--- |
| PC1 to PC3 (VLAN 10) | Passed |
| PC2 to PC4 (VLAN 20) | Passed |

### Root and port roles
`show spanning-tree root` and `show spanning-tree vlan 10` / `vlan 20` showed the planned roots and port roles.

| VLAN | Root | Blocked port |
| :--- | :--- | :--- |
| 10 | SW1 (priority 4096) | SW3 Gig0/1 (alternate) |
| 20 | SW2 (priority 4096) | SW3 Gig0/2 (alternate) |

| VLAN | Switch | Port | Role | State |
| :--- | :--- | :--- | :--- | :--- |
| 10 | SW1 | Gig0/1, Gig0/2 | Designated | Forwarding |
| 10 | SW2 | Gig0/1 | Root | Forwarding |
| 10 | SW2 | Gig0/2 | Designated | Forwarding |
| 10 | SW3 | Gig0/2 | Root | Forwarding |
| 10 | SW3 | Gig0/1 | Alternate | Blocking |
| 20 | SW2 | Gig0/1, Gig0/2 | Designated | Forwarding |
| 20 | SW1 | Gig0/1 | Root | Forwarding |
| 20 | SW1 | Gig0/2 | Designated | Forwarding |
| 20 | SW3 | Gig0/1 | Root | Forwarding |
| 20 | SW3 | Gig0/2 | Alternate | Blocking |

`show spanning-tree` added the VLAN ID to the configured priority in the bridge ID. Priority 4096 on VLAN 10 appeared as 4106, which is expected.

### PortFast
`show spanning-tree interface` showed the access ports as edge ports and forwarding. `show running-config interface` confirmed PortFast and BPDU Guard on each access port. Baseline pings still passed.

### BPDU Guard test
I connected a temporary unconfigured 2960 (SW4) to SW3 Fa0/2. The port received BPDUs and went into err-disabled. `show interfaces status` showed Fa0/2 as err-disabled, and the port was no longer forwarding. PC1 to PC3 and PC2 to PC4 pings still passed.

I removed SW4, then recovered the port on SW3 with `shutdown` and `no shutdown`. Fa0/2 cleared from err-disabled and returned to forwarding with PortFast. VLAN 20 pings still passed. No issues came up during the lab.

## What I Learned
- Bridge priority decides the root bridge. A lower priority wins, and values must be multiples of 4096.
- `root primary` and `root secondary` set priorities for you, but explicit priority values give direct control over the election.
- The priority shown in `show spanning-tree` includes the VLAN ID in the extended system ID. Priority 4096 on VLAN 10 shows as 4106.
- PortFast skips listening and learning on access ports, so a PC can forward traffic right away. It should not be used on trunks.
- BPDU Guard err-disables a PortFast port if it receives a BPDU. This stops an unauthorized switch from being connected to an edge port.
- An err-disabled port stays down until the cause is removed and the port is recovered with `shutdown` and `no shutdown`.
