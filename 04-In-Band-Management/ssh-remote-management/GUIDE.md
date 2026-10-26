# SSH Remote Management — Complete Build Guide (Blank Canvas to Finish)

> This guide starts with an **empty Packet Tracer workspace** and ends with a
> **verified, documented SSH lab**. Follow it top to bottom — no shortcuts, no
> reusing the Lab 04 file.
>
> Target folder: `04-In-Band-Management/ssh-remote-management/`

---

## What you're building

You will build this network from scratch:

```
                         [MAIN-RTR]
                         2911 router
                              │
                         Gig0/0 ↔ Gig0/1
                              │
                         [MAIN-SW]
                        2960-24TT switch
                        /     |      \
                   Fa0/1   Fa0/2   Fa0/3-4
                     │       │        │
                    PC0     PC1    PC2, PC3
                  (VLAN10) (VLAN10) (VLAN20)
                              │
                         Gig0/2 ↔ Gig0/1
                              │
                         [SUB-SW]
                        2960-24TT switch
                        /     |      \
                   Fa0/1   Fa0/2   Fa0/3-4
                     │       │        │
                    PC4     PC5    PC6, PC7
                  (VLAN10) (VLAN10) (VLAN20)
```

**End state:**
- All PCs can ping each other across VLANs (routed by MAIN-RTR).
- Both switches are manageable at `192.168.10.2` and `192.168.10.3`.
- SSH works from PC0 to both switches.
- Telnet is refused.
- The README, `configs.txt`, and `topology.png` are complete.

---

## Before you start

- Packet Tracer installed and open.
- Save the file as `ssh-remote-management.pkt` (File → Save As).
- Press **Ctrl+S** after each major step.
- Use this naming from the start: `MAIN-RTR`, `MAIN-SW`, `SUB-SW`, `PC0`–`PC7`.

---

## Quick refresher — the ideas behind this topology

If it has been a few days, read this once before touching Packet Tracer.

| Idea | One-sentence version |
|------|----------------------|
| **VLAN** | A logical switch partition. VLAN 10 and VLAN 20 behave like two separate switches even though they share the same hardware. |
| **Access port** | A switch port that belongs to exactly one VLAN and connects to an end device (a PC). |
| **Trunk port** | A switch port that carries multiple VLANs between switches or to a router, tagging frames with an 802.1Q VLAN ID. |
| **SVI** | Switch Virtual Interface — the switch's own IP interface on a VLAN, used for management (ping, Telnet, SSH). |
| **Default gateway** | The router address a device sends traffic to when the destination is on a different subnet. |
| **Router-on-a-stick** | One router physical interface split into subinterfaces, one per VLAN, each acting as that VLAN's gateway. |
| **VTY** | Virtual Teletype — the logical lines that accept remote CLI connections (Telnet or SSH). |
| **In-band management** | Managing a device over the production network through an SVI, instead of using a console cable. |

The traffic path you are building:

```text
PC in VLAN 10
   → access port on MAIN-SW
   → trunk to MAIN-RTR
   → router subinterface (gateway)
   → trunk back to MAIN-SW
   → trunk to SUB-SW
   → access port
   → PC in VLAN 20
```

SSH does not change any of that. It only changes **how you log in to the switches**
— encrypted instead of cleartext.

---

# Part 1 — Build the physical topology

## Step 1.1 — Start a blank workspace

1. Open Packet Tracer.
2. Click **File → New** (or **Ctrl+N**) for a blank canvas.
3. Immediately click **File → Save As**.
4. Save it as `ssh-remote-management.pkt` in a folder you can find easily.

You should now see an empty white workspace.

---

## Step 1.2 — Place the devices

From the **bottom-left device panel**, open the categories and drag these onto the canvas:

| Device | Category | Model | Quantity |
|--------|----------|-------|----------|
| Router | Network Devices → Routers | **2911** | 1 |
| Switch | Network Devices → Switches | **2960-24TT** | 2 |
| PC | End Devices → End Devices | **PC-PT** | 8 |

**Suggested layout:**

- Put **MAIN-RTR** at the top center.
- Put **MAIN-SW** below it.
- Put **SUB-SW** below MAIN-SW.
- Put **PC0–PC3** around MAIN-SW (left/right).
- Put **PC4–PC7** around SUB-SW (left/right).

This matches the diagram above and makes cabling easier.

---

## Step 1.3 — Rename every device

The canvas labels must match the documentation. Rename each device now.

**How to rename:**
1. Click the device on the canvas.
2. Open the **Config** tab.
3. Find the **Display Name** field at the top.
4. Change it to the name below and press **Enter**.

| Device | Display Name |
|--------|--------------|
| Router (top) | `MAIN-RTR` |
| Upper switch | `MAIN-SW` |
| Lower switch | `SUB-SW` |
| Top-left PC | `PC0` |
| Left PC | `PC1` |
| Top-right PC | `PC2` |
| Right PC | `PC3` |
| Lower-left PC (SUB-SW) | `PC4` |
| Bottom-left PC (SUB-SW) | `PC5` |
| Lower-right PC (SUB-SW) | `PC6` |
| Bottom-right PC (SUB-SW) | `PC7` |

> Why this matters: the topology image in your portfolio should show the same
> names as the README and configs. Generic `Router0` / `Switch0` labels look
> unprofessional.

---

## Step 1.4 — Cable the devices

Use **Copper Straight-Through** cables for everything. (Packet Tracer supports
auto-MDIX, so straight-through is fine for all links.)

**Where to find it:** bottom panel → **Connections** (the lightning-bolt icon) →
**Copper Straight-Through** (the solid black cable).

**How to connect:** click the first device → click the port → click the second
device → click the port.

### Cable map

| From | Port | To | Port | Purpose |
|------|------|----|------|---------|
| PC0 | FastEthernet0 | MAIN-SW | FastEthernet0/1 | VLAN 10 access |
| PC1 | FastEthernet0 | MAIN-SW | FastEthernet0/2 | VLAN 10 access |
| PC2 | FastEthernet0 | MAIN-SW | FastEthernet0/3 | VLAN 20 access |
| PC3 | FastEthernet0 | MAIN-SW | FastEthernet0/4 | VLAN 20 access |
| PC4 | FastEthernet0 | SUB-SW | FastEthernet0/1 | VLAN 10 access |
| PC5 | FastEthernet0 | SUB-SW | FastEthernet0/2 | VLAN 10 access |
| PC6 | FastEthernet0 | SUB-SW | FastEthernet0/3 | VLAN 20 access |
| PC7 | FastEthernet0 | SUB-SW | FastEthernet0/4 | VLAN 20 access |
| MAIN-RTR | GigabitEthernet0/0 | MAIN-SW | GigabitEthernet0/1 | Router-on-a-stick trunk |
| MAIN-SW | GigabitEthernet0/2 | SUB-SW | GigabitEthernet0/1 | Inter-switch trunk |

> Important: use **Gig0/1** on MAIN-SW for the router and **Gig0/2** for the
> switch-to-switch link. This matches the configs exactly.

---

## Step 1.5 — Check the links

Look at the cable ends. You should see **green triangles** on both ends of every
cable. If a link shows a red or amber dot:

- Wait 10–20 seconds (Packet Tracer takes a moment).
- Check that you used the right ports.
- Check that the device is powered on (default: yes).

Do not continue until all 10 links are green.

---

# Part 2 — Configure the PCs

Each PC needs an IP address, subnet mask, and default gateway.

## Step 2.1 — Open a PC's IP configuration

1. Click **PC0**.
2. Open the **Desktop** tab.
3. Click **IP Configuration**.
4. Select **Static**.
5. Fill in the fields.

## Step 2.2 — Enter the addresses

| PC | IPv4 Address | Subnet Mask | Default Gateway |
|----|--------------|-------------|-----------------|
| PC0 | `192.168.10.10` | `255.255.255.0` | `192.168.10.1` |
| PC1 | `192.168.10.20` | `255.255.255.0` | `192.168.10.1` |
| PC2 | `192.168.20.10` | `255.255.255.0` | `192.168.20.1` |
| PC3 | `192.168.20.20` | `255.255.255.0` | `192.168.20.1` |
| PC4 | `192.168.10.30` | `255.255.255.0` | `192.168.10.1` |
| PC5 | `192.168.10.40` | `255.255.255.0` | `192.168.10.1` |
| PC6 | `192.168.20.30` | `255.255.255.0` | `192.168.20.1` |
| PC7 | `192.168.20.40` | `255.255.255.0` | `192.168.20.1` |

## Step 2.3 — What these fields mean

- **IPv4 Address** — the PC's unique address on its VLAN.
- **Subnet Mask** — `255.255.255.0` means all devices with the same first three
  octets are in the same subnet and can talk directly.
- **Default Gateway** — the router address the PC uses when the destination is on
  another subnet (VLAN 10 → `.1`, VLAN 20 → `.1`).

> PC0–PC1 and PC4–PC5 are in VLAN 10. PC2–PC3 and PC6–PC7 are in VLAN 20.
> The gateway must match the VLAN: `.10.1` for VLAN 10, `.20.1` for VLAN 20.

---

# Part 3 — Configure the switches

## Step 3.1 — CLI basics (quick refresher)

1. Click the switch.
2. Open the **CLI** tab.
3. Press **Enter** to get a prompt.
4. The modes are:

| Prompt | Mode | How to get there |
|--------|------|------------------|
| `Switch>` | User EXEC | default |
| `Switch#` | Privileged EXEC | `enable` |
| `Switch(config)#` | Global config | `configure terminal` |
| `Switch(config-if)#` | Interface config | `interface ...` |
| `Switch(config-line)#` | Line config | `line vty ...` |

To leave a mode: `exit` (one level) or `end` (back to privileged EXEC).
`write memory` saves the config.

---

## Step 3.2 — Configure MAIN-SW

Paste this into MAIN-SW's CLI, one block at a time:

```text
enable
configure terminal
hostname MAIN-SW

vlan 10
 name SALES
vlan 20
 name ENGINEERING
exit
```

```text
interface range fastEthernet 0/1 - 2
 switchport mode access
 switchport access vlan 10

interface range fastEthernet 0/3 - 4
 switchport mode access
 switchport access vlan 20
exit
```

```text
interface gigabitEthernet 0/1
 switchport mode trunk
 no shutdown

interface gigabitEthernet 0/2
 switchport mode trunk
 no shutdown
exit
```

```text
interface vlan 10
 ip address 192.168.10.2 255.255.255.0
 no shutdown
exit

ip default-gateway 192.168.10.1

enable secret cisco123
end
write memory
```

### What this does

| Block | Meaning |
|-------|---------|
| `hostname MAIN-SW` | Names the device (prompt becomes `MAIN-SW`) |
| `vlan 10` / `vlan 20` | Creates the two VLANs |
| `switchport mode access` + `switchport access vlan X` | Puts PC ports into the correct VLAN |
| `switchport mode trunk` | Makes Gig0/1 and Gig0/2 carry multiple VLANs |
| `interface vlan 10` + IP | Creates the management SVI |
| `ip default-gateway` | Lets the switch send management replies to other subnets |
| `enable secret` | Protects privileged EXEC mode |

---

## Step 3.3 — Configure SUB-SW

Same idea, different management IP and only one trunk:

```text
enable
configure terminal
hostname SUB-SW

vlan 10
 name SALES
vlan 20
 name ENGINEERING
exit
```

```text
interface range fastEthernet 0/1 - 2
 switchport mode access
 switchport access vlan 10

interface range fastEthernet 0/3 - 4
 switchport mode access
 switchport access vlan 20
exit

interface gigabitEthernet 0/1
 switchport mode trunk
 no shutdown
exit
```

```text
interface vlan 10
 ip address 192.168.10.3 255.255.255.0
 no shutdown
exit

ip default-gateway 192.168.10.1

enable secret cisco123
end
write memory
```

> SUB-SW only needs **Gig0/1** as a trunk (it connects back to MAIN-SW).
> Gig0/2 is unused, so it stays an access port in VLAN 1.

---

# Part 4 — Configure the router

Click **MAIN-RTR** → **CLI** tab.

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
write memory
```

### What this does

| Command | Meaning |
|---------|---------|
| `interface gigabitEthernet 0/0` + `no shutdown` | Turns on the physical link to MAIN-SW |
| `interface gigabitEthernet 0/0.10` | Creates a logical subinterface for VLAN 10 |
| `encapsulation dot1Q 10` | Tags traffic for VLAN 10 |
| `ip address 192.168.10.1 ...` | Makes the router the VLAN 10 default gateway |
| `interface gigabitEthernet 0/0.20` | Same idea for VLAN 20 |

This is **router-on-a-stick**: one physical router port, two logical gateways.

---

# Part 5 — Verify the base network

Do this **before** touching SSH. If the base is broken, SSH troubleshooting
becomes confusing.

## Step 5.1 — Check VLANs and trunks on MAIN-SW

```text
show vlan brief
```

Look for:
- VLAN 10 = `Fa0/1, Fa0/2`
- VLAN 20 = `Fa0/3, Fa0/4`

```text
show interfaces trunk
```

Look for:
- `Gig0/1` — trunking
- `Gig0/2` — trunking
- Active VLANs include `1,10,20`

## Step 5.2 — Check SUB-SW

```text
show vlan brief
show interfaces trunk
```

Look for:
- VLAN 10 = `Fa0/1, Fa0/2`
- VLAN 20 = `Fa0/3, Fa0/4`
- `Gig0/1` trunking with VLANs `1,10,20`

## Step 5.3 — Check IP interfaces

On both switches:
```text
show ip interface brief
```
`Vlan10` should be `up/up` with `.2` or `.3`.

On the router:
```text
show ip interface brief
```
`Gig0/0.10` and `Gig0/0.20` should be `up/up`.

## Step 5.4 — Ping tests from PC0

Click **PC0** → **Desktop** → **Command Prompt**:

```text
ping 192.168.10.30
ping 192.168.20.40
ping 192.168.10.2
ping 192.168.10.3
```

| Test | Expected |
|------|----------|
| PC0 → PC4 (`.10.30`) | Reply — same VLAN, across the trunk |
| PC0 → PC7 (`.20.40`) | Reply — routed by MAIN-RTR |
| PC0 → MAIN-SW (`.10.2`) | Reply — management SVI |
| PC0 → SUB-SW (`.10.3`) | Reply — management SVI across the trunk |

> The **first** ping may time out while ARP resolves. Run it twice if needed.

## Step 5.5 — If something fails

| Problem | Check |
|---------|-------|
| Same-VLAN ping fails | `show vlan brief`, port assignments, cable |
| Cross-VLAN ping fails | Router subinterfaces, `encapsulation dot1Q`, PC gateway |
| Switch SVI unreachable | `show ip interface brief`, VLAN 10 exists and is up |
| Trunk not up | `show interfaces trunk`, `switchport mode trunk` on both ends |
| Nothing works | Wrong cable/port, device powered off, link lights red |

Do not proceed until all four pings pass.

---

# Part 6 — Configure SSH (both switches)

Now replace Telnet with SSH. Do this on **MAIN-SW**, then repeat exactly on
**SUB-SW**.

## Step 6.1 — Enter the SSH configuration

### 6.1a — Local user and domain name

```text
enable
configure terminal

username admin privilege 15 secret Cisco123!

ip domain-name enterprise.local
```

> Use the full `username` command. Packet Tracer may accept `user` as an
> abbreviation, but the full form is unambiguous and matches `configs.txt`.

### 6.1b — Generate the RSA key pair (interactive)

Run this command **by itself** — do not append `modulus 1024`:

```text
crypto key generate rsa
```

Packet Tracer will prompt you:

```text
The name for the keys will be: MAIN-SW.enterprise.local
Choose the size of the key modulus in the range of 360 to 2048 for your
General Purpose Keys. Choosing a key modulus greater than 512 may take
a few minutes.

How many bits in the modulus [512]:
```

Type `1024` and press **Enter**. You should see:

```text
% Generating 1024 bit RSA keys, keys will be non-exportable...[OK]
```

> ⚠️ **Do not type `crypto key generate rsa modulus 1024` as one line.** The
> 2960 in Packet Tracer rejects the inline `modulus` argument with
> `% Invalid input detected at '^' marker`. The interactive form above is the
> reliable way.

### 6.1c — Force SSHv2 and secure the VTY lines

After the key generation finishes, you are back at `MAIN-SW(config)#`. Paste:

```text
ip ssh version 2

line vty 0 4
 login local
 transport input ssh
 exit

end
write memory
```

## Step 6.2 — What each command does

| Command | Why it matters |
|---------|----------------|
| `username admin privilege 15 secret Cisco123!` | Creates the account SSH will authenticate |
| `ip domain-name enterprise.local` | Required before RSA keys can be generated |
| `crypto key generate rsa` | Starts interactive key generation; enter `1024` at the modulus prompt |
| `ip ssh version 2` | Disables obsolete SSHv1 |
| `line vty 0 4` | Selects the five remote-access lines |
| `login local` | Uses the local user account instead of a shared line password |
| `transport input ssh` | Accepts SSH and **refuses Telnet** |

## Step 6.3 — Repeat on SUB-SW

Run the exact same sequence on **SUB-SW**:

1. `username admin privilege 15 secret Cisco123!`
2. `ip domain-name enterprise.local`
3. `crypto key generate rsa` → enter `1024`
4. `ip ssh version 2`
5. `line vty 0 4` → `login local` → `transport input ssh`

## Step 6.4 — Common SSH mistakes

- Typing `crypto key generate rsa modulus 1024` as one line → PT's 2960 rejects the inline `modulus` argument. Run `crypto key generate rsa`, then enter `1024` at the prompt.
- Typing `user` instead of `username` → PT may accept the abbreviation, but use the full command.
- Forgetting `ip domain-name` → key generation errors.
- Using a 512-bit modulus → SSHv2 won't start. Use **1024**.
- Leaving `login` instead of `login local` → the `admin` account is ignored.
- Leaving `transport input all` → Telnet still works.
- Configuring only one switch → the other still accepts Telnet.

---

# Part 7 — Verify SSH and prove Telnet is blocked

## Step 7.1 — Check SSH status on both switches

On MAIN-SW:
```text
show ip ssh
```
Expected:
```text
SSH Enabled - version 2.0
Authentication timeout: 120 secs; Authentication retries: 3
```

Repeat on SUB-SW.

## Step 7.2 — Check the VTY configuration

```text
show running-config | begin line vty
```
Expected:
```text
line vty 0 4
 login local
 transport input ssh
```

> If your Packet Tracer version supports it, `show running-config | section line vty`
> gives the same block more cleanly. `| begin` works everywhere.

## Step 7.3 — SSH from PC0

Click **PC0** → **Desktop** → **Command Prompt**:

```text
ssh -l admin 192.168.10.3
```

Password: `Cisco123!`

You should land at:
```text
SUB-SW#
```

> `-l admin` means "log in as user admin".
> If your Packet Tracer version's PC does not support the `ssh` command, use
> `show ip ssh` and the Telnet-blocked test to verify, then note it in the README.

## Step 7.4 — Prove Telnet is refused

From PC0:
```text
telnet 192.168.10.3
```

You should **not** get a login prompt. Packet Tracer will report
`Connection refused` or time out. Either result means Telnet is blocked.

## Step 7.5 — Inspect the active session

While logged into SUB-SW via SSH:
```text
show ssh
show users
```

You should see an SSHv2 session for user `admin` from `192.168.10.10`.

## Step 7.6 — Test the second switch

Repeat the SSH test against MAIN-SW:
```text
ssh -l admin 192.168.10.2
```
And the Telnet test:
```text
telnet 192.168.10.2
```

Both switches must pass both tests.

---

# Part 8 — Capture evidence for the portfolio

Copy these as **text** into the README (not screenshots):

- [ ] `show ip ssh` — MAIN-SW
- [ ] `show ip ssh` — SUB-SW
- [ ] `show running-config | begin line vty` — SUB-SW
- [ ] Successful `ssh -l admin 192.168.10.3` session
- [ ] Failed `telnet 192.168.10.3` attempt
- [ ] `show ssh` and `show users` output

Also produce a clean topology image:
1. Close all PC/CLI windows.
2. Use the zoom controls (bottom-right) or **View → Fit to Window**.
3. Take a screenshot of the **canvas only** (device names visible).
4. Save it as `topology.png` in this folder.

---

# Part 9 — Document and finish

## Step 9.1 — Review the README

Open `README.md` in VS Code and confirm:

1. The topology image is linked: `![Topology Diagram](topology.png)`.
2. The verification outputs match what your devices showed.
3. The checklist reflects the work you completed.

The README in this folder is already finalized for this run; if you rebuild the
lab later, update the outputs to match the new device text.

## Step 9.2 — Check `configs.txt`

`configs.txt` already contains the full base + SSH configuration for all three
devices. Compare it with what you actually ran and update it if you changed
anything (passwords, hostnames, ports).

## Step 9.3 — Commit and push

```bash
git add 04-In-Band-Management/ssh-remote-management
git commit -m "Add SSH remote management lab (SSH-only VTY)"
git push origin main
```


```markdown
- [x] **8.1 — SSH access** — crypto key, SSH-only VTY → Telnet rejected, SSH works
```

---

# Part 10 — Optional hardening (do after the core lab works)

Apply on both switches:

```text
configure terminal
service password-encryption
banner motd # Unauthorized access is prohibited #
line vty 0 4
 exec-timeout 5 0
 exit
ip ssh time-out 60
ip ssh authentication-retries 3
no ip http server
no ip http secure-server
end
write memory
```

**Bonus challenge — restrict SSH to VLAN 10:**

```text
configure terminal
access-list 10 permit 192.168.10.0 0.0.0.255
line vty 0 4
 access-class 10 in
 exit
end
write memory
```

Then prove a VLAN 20 PC (e.g. PC2 at `192.168.20.10`) can no longer SSH in.

**Bonus — manage the router over SSH too:**

MAIN-RTR already has an IP on VLAN 10 (`192.168.10.1`). Repeat the same SSH
block on it, then test from PC0:

```text
ssh -l admin 192.168.10.1
```

This is optional — the core lab only requires SSH on the two switches.

---

# Troubleshooting reference

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `% Invalid input detected at '^' marker` | Inline `modulus 1024` not supported by PT's 2960 | Run `crypto key generate rsa`, then enter `1024` at the prompt |
| `% Please create RSA keys` | No key pair | `crypto key generate rsa`, then enter `1024` |
| `% No domain name` | Missing domain | `ip domain-name enterprise.local` |
| SSH connection refused | VTY not set to SSH | `transport input ssh` |
| Login fails | Not using local auth | `login local` + `username ... secret ...` |
| Key generation fails | Modulus too small | Use **1024** |
| Telnet still works | VTY still allows it | `show run \| begin line vty` |
| Can't ping SVI | VLAN/trunk/gateway issue | `show ip int brief`, `show vlan brief`, `show int trunk` |
| Cross-VLAN ping fails | Router subinterface issue | Check `encapsulation dot1Q` and IPs |
| Link light red | Wrong port/cable | Re-check the cable map |

---

# Done checklist

- [ ] Blank canvas → all 10 cables connected, link lights green
- [ ] All 8 PCs configured with correct IP/mask/gateway
- [ ] MAIN-SW: VLANs, access ports, 2 trunks, SVI `.2`, default gateway
- [ ] SUB-SW: VLANs, access ports, 1 trunk, SVI `.3`, default gateway
- [ ] MAIN-RTR: Gig0/0 up, subinterfaces `.10` and `.20`
- [ ] All four PC0 pings pass
- [ ] SSH configured on both switches
- [ ] `show ip ssh` = version 2.0 on both
- [ ] SSH login from PC0 works to both switches
- [ ] Telnet is refused on both switches
- [ ] `show ssh` / `show users` captured
- [ ] `topology.png` added
- [ ] README updated with actual outputs
- [ ] Committed and pushed

---

*When everything above is checked, the lab is complete and portfolio-ready.*
