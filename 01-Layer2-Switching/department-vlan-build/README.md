# Lab: Department VLAN Build

## Objective
Built a single-switch VLAN setup to separate HR and Sales traffic. Four PCs were split across VLAN 10 and VLAN 20.

## Topology
![Topology Diagram](topology.png)

| Device | Switch Port | VLAN | Department |
| :--- | :--- | :--- | :--- |
| PC0 | Fa0/1 | 10 | HR |
| PC1 | Fa0/2 | 10 | HR |
| PC2 | Fa0/3 | 20 | Sales |
| PC3 | Fa0/4 | 20 | Sales |

## Design
VLAN 10 is HR and VLAN 20 is Sales. Fa0/1 and Fa0/2 are access ports in VLAN 10, and Fa0/3 and Fa0/4 are access ports in VLAN 20. No router or Layer 3 switch was configured.

Full configuration: [configs.txt](configs.txt)

## Verification
| Test | Result |
| :--- | :--- |
| PC0 pinged PC1 (same VLAN) | Passed |
| PC0 pinged PC2 (different VLAN) | Failed as expected |

The cross-VLAN ping failed because there was no Layer 3 device to route between the VLANs. That was the expected result and confirmed the two VLANs were separate broadcast domains.

## What I Learned
- A VLAN is a broadcast domain. Same-VLAN traffic stayed local, and cross-VLAN traffic needed a Layer 3 device.
- The failed ping was the correct result, not a fault.
- The port-to-VLAN map matters as much as the topology diagram.
