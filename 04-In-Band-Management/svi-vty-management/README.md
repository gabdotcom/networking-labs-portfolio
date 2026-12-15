# Lab: In-Band Switch Management (SVI & VTY)

## Objective
Configured in-band management on two switches. Each switch has an SVI in VLAN 10, a default gateway, and VTY lines for remote Telnet access. Builds on the multi-switch trunking lab.

## Topology
![Topology Diagram](topology.png)

| Device | VLAN | IP Address (/24) | Default Gateway |
| :--- | :--- | :--- | :--- |
| PC0, PC1 | 10 SALES | 192.168.10.10, .20 | 192.168.10.1 |
| PC2, PC3 | 20 ENGINEERING | 192.168.20.10, .20 | 192.168.20.1 |
| PC4, PC5 | 10 SALES | 192.168.10.30, .40 | 192.168.10.1 |
| PC6, PC7 | 20 ENGINEERING | 192.168.20.30, .40 | 192.168.20.1 |
| MAIN-SW | 10 (SVI) | 192.168.10.2 | 192.168.10.1 |
| SUB-SW | 10 (SVI) | 192.168.10.3 | 192.168.10.1 |
| MAIN-RTR | 10 / 20 | 192.168.10.1 / 192.168.20.1 | - |

## Context
Switches are managed in-band through an SVI and VTY lines, not a console cable. A Layer 2 switch needs `ip default-gateway` so management traffic can leave the local subnet. Telnet is used here; SSH replaces it in the next lab.

## Configuration
Full configurations: [configs.txt](configs.txt)

```text
! MAIN-SW
interface vlan 10
 ip address 192.168.10.2 255.255.255.0
 no shutdown
ip default-gateway 192.168.10.1

line vty 0 4
 password cisco123
 login
 transport input telnet

! SUB-SW
interface vlan 10
 ip address 192.168.10.3 255.255.255.0
 no shutdown
ip default-gateway 192.168.10.1
```

The switch SVIs sit in VLAN 10. The default gateway points to the router subinterface.

## Verification
`show ip interface brief` showed `Vlan10` up/up on MAIN-SW with 192.168.10.2.

PC0 pinged both switches:

```text
Reply from 192.168.10.2: bytes=32 time<1ms TTL=255
Reply from 192.168.10.3: bytes=32 time<1ms TTL=255
```

TTL 255 showed the replies came from the switches themselves.

PC0 opened Telnet to SUB-SW:

```text
C:\> telnet 192.168.10.3
Trying 192.168.10.3 ...
Connected to 192.168.10.3.

User Access Verification

Password:
SUB-SW> enable
Password:
SUB-SW#
```

The Telnet session reached the remote switch's VTY lines.

## What I Learned
- An SVI gives a switch an IP address on a VLAN for in-band management.
- A Layer 2 switch needs `ip default-gateway` to reach management clients outside its subnet.
- The management VLAN must be allowed on every trunk on the path.
- Telnet sends credentials in cleartext. That is why the next lab replaces it with SSH.

> Next: [SSH Remote Management](../ssh-remote-management/)
