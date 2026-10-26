# Lab: SSH Remote Management (Secure In-Band Management)

## Objective
Configured encrypted SSH remote management on two Cisco switches, replacing insecure Telnet access. The lab rebuilds the 8-PC, 2-switch, 2-VLAN topology from Lab 04 from scratch, adds a local user database, generates a 1024-bit RSA key pair, and restricts VTY access to SSH version 2.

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
Telnet sends every keystroke — including usernames and passwords — in cleartext. Anyone who can capture traffic on the path can read the whole session. SSH encrypts the session and authenticates both ends, which is why production networks disable Telnet and standardize on SSH.

This lab recreates the management SVIs and VTY lines from Lab 04, but changes the authentication model: instead of a single shared line password, VTY lines authenticate against a local user database, and only SSHv2 is accepted. The RSA key pair generated on each switch enables the encrypted session.

## Configuration Snippets

> The full base-network and SSH configurations for all three devices are in [`configs.txt`](configs.txt). The snippets below isolate the SSH-specific commands.

### Phase 1: Local User and Domain Name
```text
username admin privilege 15 secret Cisco123!
ip domain-name enterprise.local
```
Creates a privilege-15 administrator account and sets the domain name required before RSA keys can be generated.

### Phase 2: RSA Key Pair and SSH Version
```text
crypto key generate rsa
! At the prompt: How many bits in the modulus [512]: 1024
ip ssh version 2
```
Starts interactive RSA key generation; enter `1024` at the modulus prompt. Then forces SSHv2. The key name is derived from the hostname and domain.

### Phase 3: SSH-Only VTY Lines
```text
line vty 0 4
 login local
 transport input ssh
```
VTY lines now authenticate against the local user database and accept SSH only. Telnet attempts are refused.

## Verification & Testing

### 1. SSH Status (MAIN-SW)
```text
MAIN-SW# show ip ssh
SSH Enabled - version 2.0
Authentication timeout: 120 secs; Authentication retries: 3
```
SSH is enabled on MAIN-SW and running version 2.0 with the default authentication timeout and retry count.

### 2. SSH Status (SUB-SW)
```text
SUB-SW# show ip ssh
SSH Enabled - version 2.0
Authentication timeout: 120 secs; Authentication retries: 3
```
The same SSHv2 configuration is active on SUB-SW, confirming the remote switch is ready for encrypted management.

### 3. SSH Login from PC0 (VLAN 10)
```text
C:\> ssh -l admin 192.168.10.3
Password:
SUB-SW#
```
The SSH client authenticates against the local user database and lands directly in privileged EXEC mode (privilege 15).

### 4. Telnet Is Rejected
```text
C:\> telnet 192.168.10.3
Trying 192.168.10.3 ...
% Connection refused by remote host
```
Packet Tracer may report "Connection refused" or simply time out; either result proves Telnet is no longer accepted on the VTY lines.

### 5. Active SSH Session
```text
SUB-SW# show ssh
Connection Version Mode Encryption  Hmac         State                 Username
0          2.0     IN   aes128-cbc  hmac-sha1    Session started       admin
0          2.0     OUT  aes128-cbc  hmac-sha1    Session started       admin

SUB-SW# show users
    Line       User       Host(s)              Idle       Location
*  0 vty 0     admin      192.168.10.10        00:00:00   192.168.10.10
```
The active session is visible as an encrypted SSH connection authenticated as `admin` from PC0.

## What I Learned
- SSH needs four pieces working together: a local user account, `ip domain-name`, an RSA key pair, and VTY lines set to `login local` plus `transport input ssh`.
- `transport input ssh` is what actually blocks Telnet. Enabling SSH is not enough if the VTY lines still accept Telnet.
- `show ip ssh` confirms the protocol version; `show running-config | begin line vty` confirms the authentication and transport settings.
- The switches terminate their own SSH sessions. The router carries the management traffic but does not generate keys or authenticate users for the switches.

### Issues I Hit
- Packet Tracer's 2960 rejected `crypto key generate rsa modulus 1024` with `% Invalid input detected at '^' marker`. I ran `crypto key generate rsa` and entered `1024` at the prompt instead.
- I abbreviated `username` as `user`, and Packet Tracer accepted it. I re-entered the full command so the configuration is readable and portable.

## Optional Hardening

> **Scope note:** Part 10 optional hardening (MOTD banner, VTY `exec-timeout`,
> HTTP server disable, and ACL restriction) was **not applied** in this run.
> The commands below are documented as a next-step extension.

```text
service password-encryption
banner motd # Unauthorized access is prohibited #
line vty 0 4
 exec-timeout 5 0
 exit
ip ssh time-out 60
ip ssh authentication-retries 3
no ip http server
no ip http secure-server
```
Additional hardening that reduces the attack surface and limits idle sessions.

**Bonus challenge:** restrict SSH to the SALES subnet with an ACL:
```text
access-list 10 permit 192.168.10.0 0.0.0.255
line vty 0 4
 access-class 10 in
```
Then prove a PC in VLAN 20 can no longer SSH into the switch.

## Verification Checklist
- [x] Base network rebuilt and all pings pass
- [x] `ip domain-name` set on both switches
- [x] `username admin privilege 15 secret ...` on both switches
- [x] RSA keys generated with a 1024-bit modulus
- [x] `ip ssh version 2` on both switches
- [x] VTY lines set to `login local` and `transport input ssh`
- [x] `show ip ssh` confirms SSHv2 is enabled
- [x] SSH login from PC0 succeeds
- [x] Telnet from PC0 is refused
