# Lab: In-Band Switch Management (SVI & VTY)

## Objective
Configured in-band management on two Cisco switches so they can be administered remotely over the production network. The lab builds an 8-PC, 2-switch, 2-VLAN topology with router-on-a-stick routing, assigns each switch a management IP address on an SVI (Switch Virtual Interface), and enables remote CLI access through VTY (Virtual Teletype) lines.

## Network Topology
![Topology Diagram](topology.png)

## Network Topology & IP Addressing Scheme

| Device Name | Interface | Assigned VLAN / Function | IP Address | Subnet Mask | Default Gateway |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **PC0 (MAIN-SW)** | Fa0/1 | VLAN 10 (SALES) | 192.168.10.10 | 255.255.255.0 | 192.168.10.1 |
| **PC1 (MAIN-SW)** | Fa0/2 | VLAN 10 (SALES) | 192.168.10.20 | 255.255.255.0 | 192.168.10.1 |
| **PC2 (MAIN-SW)** | Fa0/3 | VLAN 20 (ENGINEERING) | 192.168.20.10 | 255.255.255.0 | 192.168.20.1 |
| **PC3 (MAIN-SW)** | Fa0/4 | VLAN 20 (ENGINEERING) | 192.168.20.20 | 255.255.255.0 | 192.168.20.1 |
| **PC4 (SUB-SW)** | Fa0/1 | VLAN 10 (SALES) | 192.168.10.30 | 255.255.255.0 | 192.168.10.1 |
| **PC5 (SUB-SW)** | Fa0/2 | VLAN 10 (SALES) | 192.168.10.40 | 255.255.255.0 | 192.168.10.1 |
| **PC6 (SUB-SW)** | Fa0/3 | VLAN 20 (ENGINEERING) | 192.168.20.30 | 255.255.255.0 | 192.168.20.1 |
| **PC7 (SUB-SW)** | Fa0/4 | VLAN 20 (ENGINEERING) | 192.168.20.40 | 255.255.255.0 | 192.168.20.1 |
| **MAIN-SW** | SVI VLAN 10 | Switch management | 192.168.10.2 | 255.255.255.0 | 192.168.10.1 |
| **SUB-SW** | SVI VLAN 10 | Switch management | 192.168.10.3 | 255.255.255.0 | 192.168.10.1 |
| **MAIN-SW** | Gig0/1 | Trunk to Router | Unassigned | Unassigned | N/A |
| **MAIN-SW** | Gig0/2 | Inter-Switch Trunk to SUB-SW | Unassigned | Unassigned | N/A |
| **SUB-SW** | Gig0/1 | Inter-Switch Trunk to MAIN-SW | Unassigned | Unassigned | N/A |
| **MAIN-RTR** | Gig0/0.10 | Subinterface (VLAN 10 Gateway) | 192.168.10.1 | 255.255.255.0 | N/A |
| **MAIN-RTR** | Gig0/0.20 | Subinterface (VLAN 20 Gateway) | 192.168.20.1 | 255.255.255.0 | N/A |

Multi-switch topology mapping access ports, inter-switch trunks, management SVIs, and IP subnets.

## Real-World Context
In a real enterprise, network equipment is housed in secured wiring closets across multiple floors or buildings. Engineers do not use a physical console cable for routine tasks. Instead, each switch is assigned a management IP address on an SVI and accessed remotely through VTY lines — this is called **in-band management** because management traffic travels over the production network. (Out-of-band management uses the console or AUX port instead.)

In this lab, VLAN 10 serves as the management VLAN: both switch SVIs sit in VLAN 10, and `ip default-gateway` points them at the router so they can be reached from other subnets. VTY lines 0–4 provide remote Telnet access to the switches.

## Configuration Snippets

### Phase 1: Switch 1 Configuration (MAIN-SW)
```text
enable
configure terminal

hostname MAIN-SW
ip domain-name enterprise.local

vlan 10
 name SALES
vlan 20
 name ENGINEERING
exit

interface range fastEthernet 0/1 - 2
 switchport mode access
 switchport access vlan 10

interface range fastEthernet 0/3 - 4
 switchport mode access
 switchport access vlan 20

interface gigabitEthernet 0/1
 switchport mode trunk
 no shutdown

interface gigabitEthernet 0/2
 switchport mode trunk
 no shutdown

! Management SVI (VLAN 10)
interface vlan 10
 ip address 192.168.10.2 255.255.255.0
 no shutdown
exit

ip default-gateway 192.168.10.1

enable secret cisco123
line vty 0 4
 password cisco123
 login
 transport input telnet
end
```
VLANs, access ports, trunks, the management SVI, default gateway, and VTY lines for remote access. Credentials are lab-only.

### Phase 2: Switch 2 Configuration (SUB-SW)
```text
enable
configure terminal

hostname SUB-SW
ip domain-name enterprise.local

vlan 10
 name SALES
vlan 20
 name ENGINEERING
exit

interface range fastEthernet 0/1 - 2
 switchport mode access
 switchport access vlan 10

interface range fastEthernet 0/3 - 4
 switchport mode access
 switchport access vlan 20

interface gigabitEthernet 0/1
 switchport mode trunk
 no shutdown

! Management SVI (VLAN 10)
interface vlan 10
 ip address 192.168.10.3 255.255.255.0
 no shutdown
exit

ip default-gateway 192.168.10.1

enable secret cisco123
line vty 0 4
 password cisco123
 login
 transport input telnet
end
```
The remote switch receives its own management SVI (192.168.10.3) and matching VTY configuration so it can be reached across the trunk.

### Phase 3: Router Configuration (MAIN-RTR)
```text
enable
configure terminal

hostname MAIN-RTR

interface gigabitEthernet 0/0
 no shutdown
exit

interface gigabitEthernet 0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0

interface gigabitEthernet 0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
end
```
Router-on-a-stick gateways for VLANs 10 and 20. The switches use 192.168.10.1 as their default gateway for management traffic.

## Verification & Testing

### 1. Management SVI Status (MAIN-SW)
```text
MAIN-SW# show ip interface brief
Interface              IP-Address      OK? Method Status                Protocol
FastEthernet0/1        unassigned      YES unset  up                    up
FastEthernet0/2        unassigned      YES unset  up                    up
FastEthernet0/3        unassigned      YES unset  up                    up
FastEthernet0/4        unassigned      YES unset  up                    up
GigabitEthernet0/1     unassigned      YES unset  up                    up
GigabitEthernet0/2     unassigned      YES unset  up                    up
Vlan10                 192.168.10.2    YES manual up                    up
```
The management SVI `Vlan10` is up/up with the assigned management address, confirming in-band reachability.

### 2. Management Reachability from a PC (PC0)
Pinged both switch SVIs from PC0 (192.168.10.10):
```text
C:\> ping 192.168.10.2

Pinging 192.168.10.2 with 32 bytes of data:

Reply from 192.168.10.2: bytes=32 time<1ms TTL=255
Reply from 192.168.10.2: bytes=32 time<1ms TTL=255
Reply from 192.168.10.2: bytes=32 time<1ms TTL=255
Reply from 192.168.10.2: bytes=32 time<1ms TTL=255

C:\> ping 192.168.10.3

Pinging 192.168.10.3 with 32 bytes of data:

Reply from 192.168.10.3: bytes=32 time<1ms TTL=255
Reply from 192.168.10.3: bytes=32 time<1ms TTL=255
Reply from 192.168.10.3: bytes=32 time<1ms TTL=255
Reply from 192.168.10.3: bytes=32 time<1ms TTL=255
```
Both management SVIs answer ICMP with TTL 255 (a locally generated reply), proving the switches are reachable across the network.

### 3. Remote Telnet Login (PC0 → SUB-SW)
```text
C:\> telnet 192.168.10.3
Trying 192.168.10.3 ...
Connected to 192.168.10.3.
Escape character is '^]'.

User Access Verification

Password:
SUB-SW> enable
Password:
SUB-SW# conf t
Enter configuration commands, one per line.  End with CNTL/Z.
SUB-SW(config)#
```
A successful Telnet session from PC0 into the remote switch's VTY lines, confirming remote CLI administration works without a console cable.

## What I Learned
- An SVI gives the switch its own IP address on a VLAN. That is how the device is managed in-band, over the production network.
- A Layer 2 switch needs `ip default-gateway` so management traffic can leave the local subnet.
- The management VLAN has to be allowed across every trunk on the path. If it is pruned or missing from a trunk, the switch becomes unreachable even though the physical link is up.
- Telnet works, but it sends credentials in cleartext. That limitation led directly to the SSH lab.

> **Security note:** Telnet sends credentials in cleartext. Production networks should use SSH instead. SSH remote management is the next lab in this section: [SSH Remote Management](../ssh-remote-management/).
