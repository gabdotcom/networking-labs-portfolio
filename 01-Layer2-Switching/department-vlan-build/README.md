# Lab: Department VLAN Build

## Objective
Configured VLAN segmentation on a Cisco switch to separate traffic between different departments (HR and Sales) using a single switch and multiple PCs.

## Network Topology
![Topology Diagram](topology.png)

## Verification & Testing
* **Test 1:** Pinged from HR PC1 to HR PC2 → **Success** (devices on the same VLAN can communicate).
* **Test 2:** Pinged from HR PC1 to Sales PC1 → **Failed (As expected)**, proving that the Layer 2 VLAN boundary is successfully isolating the broadcast domains.

## What I Learned
- A VLAN is a broadcast domain, not just a label. Same-VLAN traffic switched locally; the cross-VLAN ping failed because no router was present.
- The failure in Test 2 was the correct result, not a fault. It confirmed that Layer 2 isolation was working.
- A topology image alone is not enough. The VLAN-to-port map and IP plan need to be written down as well, which I added in the later labs.
