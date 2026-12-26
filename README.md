# Lab Portfolio

Cisco Packet Tracer labs I built while working through the CCNA. Each lab folder contains a README, the full device configurations, and a topology diagram.

## Layer 2 Switching and VLANs

- [Department VLAN Build](./01-Layer2-Switching/department-vlan-build/) - Two VLANs on one switch with PCs separated by department.
- [VTP Server, Client, and Transparent Modes](./01-Layer2-Switching/vtp-server-client-transparent/) - Three switches sharing VLANs with VTP, including a transparent switch with a local VLAN.
- [VLAN and Trunk Troubleshooting](./01-Layer2-Switching/vlan-troubleshooting/) - Four trunk and VLAN faults, diagnosed with show commands and fixed one at a time.
- [STP Fundamentals](./01-Layer2-Switching/stp-fundamentals/) - Three switches with redundant links, per-VLAN root bridges, and a trunk failover test.
- [STP Tuning](./01-Layer2-Switching/stp-tuning/) - Explicit bridge priorities, PortFast and BPDU Guard on access ports, and a rogue switch test.

## Routing and Inter-VLAN

- [Router-on-a-Stick Inter-VLAN Routing](./02-Routing-Inter_VLAN/router-on-a-stick/) - One router trunk link routing between VLAN 10 and VLAN 20.
- [Multi-Switch Trunking and Inter-VLAN Routing](./03-Multi-Switch-Trunking/enterprise-multiswitch-trunking/) - Two switches, an 802.1Q trunk, and router-on-a-stick gateways.

## In-Band Management

- [In-Band Switch Management (SVI & VTY)](./04-In-Band-Management/svi-vty-management/) - Switch management over the network with an SVI, default gateway, and VTY lines.
- [SSH Remote Management (Secure In-Band Management)](./04-In-Band-Management/ssh-remote-management/) - Replacing Telnet with SSH-only management using local users and RSA keys.
