# Lab: Department VLAN Build

## Objective
Built a single-switch VLAN to separate HR and Sales traffic. Four PCs were split across two VLANs.

## Topology
![Topology Diagram](topology.png)

| Device | Switch Port | VLAN | Department |
| :--- | :--- | :--- | :--- |
| PC0 | Fa0/1 | 10 | HR |
| PC1 | Fa0/2 | 10 | HR |
| PC2 | Fa0/3 | 20 | Sales |
| PC3 | Fa0/4 | 20 | Sales |

## Configuration
Full configuration: [configs.txt](configs.txt)

```text
vlan 10
 name HR
vlan 20
 name Sales

interface range fastEthernet 0/1 - 2
 switchport mode access
 switchport access vlan 10

interface range fastEthernet 0/3 - 4
 switchport mode access
 switchport access vlan 20
```

## Verification
- PC0 pinged PC1 (same VLAN): successful.
- PC0 pinged PC2 (different VLAN): failed.

The cross-VLAN ping failed because no router or Layer 3 switch was configured. That was the expected result and confirmed the VLANs were separate Layer 2 domains.

## What I Learned
- A VLAN is a broadcast domain. Same-VLAN traffic stayed local; cross-VLAN traffic needed a Layer 3 device.
- The failed ping was the correct result, not a fault.
- The port-to-VLAN map is as important as the topology image.
