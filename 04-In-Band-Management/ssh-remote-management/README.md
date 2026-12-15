# Lab: SSH Remote Management (Secure In-Band Management)

## Objective
Configured SSH-only remote management on two switches, replacing Telnet with a local user database, RSA keys, and SSH version 2. Builds on the in-band management lab.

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
Telnet sends credentials in cleartext. SSH encrypts the session and authenticates both ends. Production networks should disable Telnet on VTY lines.

## Configuration
Full configurations: [configs.txt](configs.txt)

```text
! Local user and domain
username admin privilege 15 secret Cisco123!
ip domain-name enterprise.local

! RSA key pair (enter 1024 at the prompt)
crypto key generate rsa
ip ssh version 2

! VTY lines
line vty 0 4
 login local
 transport input ssh
```

`login local` authenticates against the local user database. `transport input ssh` blocks Telnet.

## Verification
`show ip ssh` on both switches:

```text
SSH Enabled - version 2.0
Authentication timeout: 120 secs; Authentication retries: 3
```

SSH login from PC0:

```text
C:\> ssh -l admin 192.168.10.3
Password:
SUB-SW#
```

The login landed directly in privileged EXEC because the user has privilege 15.

Telnet was rejected:

```text
C:\> telnet 192.168.10.3
Trying 192.168.10.3 ...
% Connection refused by remote host
```

## What I Learned
- SSH needs four pieces: a local user account, `ip domain-name`, an RSA key pair, and VTY lines set to `login local` and `transport input ssh`.
- `transport input ssh` is what blocks Telnet. Enabling SSH is not enough if the VTY lines still accept Telnet.
- `show ip ssh` confirms the protocol version; the running config confirms the VTY transport and authentication settings.
- The switches terminate their own SSH sessions. The router carries the management traffic but does not authenticate users for the switches.

### Issues I Hit
- Packet Tracer's 2960 rejected `crypto key generate rsa modulus 1024` with `% Invalid input detected at '^' marker`. I ran `crypto key generate rsa` and entered `1024` at the prompt instead.
- I abbreviated `username` as `user`, and Packet Tracer accepted it. I re-entered the full command so the configuration is readable and portable.
