# Lab: Department VLAN Build

## 🎯 Objective
Configured VLAN segmentation on a Cisco switch to separate traffic between different departments (HR and Sales) using a single switch and multiple PCs.

## 🖧 Network Topology
![Topology Diagram](topology.png)

## ✅ Verification & Testing
* **Test 1:** Pinged from HR PC1 to HR PC2 $\rightarrow$ **Success** (devices on the same VLAN can communicate).
* **Test 2:** Pinged from HR PC1 to Sales PC1 $\rightarrow$ **Failed (As expected)**, proving that the Layer 2 VLAN boundary is successfully isolating the broadcast domains.