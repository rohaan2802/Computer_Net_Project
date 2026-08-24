# Cisco Packet Topology

Computer Networks capstone in **Cisco Packet Tracer**: a multi-site lab on addressing plan **39.x.x.x** with **OSPF**, **EIGRP**, **RIP**, mutual redistribution, **NAT**, extended **ACLs**, and **DHCP relay** (`ip helper-address`). Packet Tracer binaries, VLSM PDFs, topology art, and a command checklist (`qwerty.txt`) live under `CNET_PROJECT/` with file prefix **E_22I-2327**.

---

## Table of contents

1. [Problem and context](#problem-and-context)
2. [Features](#features)
3. [Architecture](#architecture)
4. [IP plan and ACL map (39.x)](#ip-plan-and-acl-map-39x)
5. [All commands from `qwerty.txt`](#all-commands-from-qwertytxt)
6. [File-by-file](#file-by-file)
7. [Inputs and outputs](#inputs-and-outputs)
8. [Tech stack](#tech-stack)
9. [Repository structure](#repository-structure)
10. [Build and run](#build-and-run)
11. [Usage](#usage)
12. [Constants](#constants)
13. [Limitations](#limitations)
14. [Extending](#extending)
15. [Author](#author)

---

## Problem and context

The CNET project (see `Project Description.pdf`, `Project_Rubric.pdf`, `Net.docx`) asks for an enterprise-style Packet Tracer topology: several LANs (named **Network A, E, L**, … in the ACL notes), shared servers (TFTP, data, web), VLSM addressing, and **more than one IGP**. Border routers must **redistribute** so sites using OSPF still reach EIGRP (and RIP) prefixes. Security is demonstrated with **extended ACLs** that deny specific client→server pairs while permitting the rest. Hosts get addresses via DHCP, so LAN interfaces need **`ip helper-address`** pointing at the DHCP server.

`qwerty.txt` is the viva/demo script: what to type on routers and PCs, plus the exact ACL and helper examples the topology is expected to contain.

---

## Features

- Original and modified Packet Tracer files: `E_22I-2327.pkt`, `E_22I-2327_Modified.pkt`, zip backup.
- VLSM documentation trail (`VLSM and IP planning.pdf` and `_new` / `_new_1` revisions) plus `Project IP Addresses.pdf`.
- Topology PNG, mermaid SVG/PNG exports (2025-12-07 and 2025-12-09).
- Multi-protocol routing: OSPF process **1**, EIGRP AS **11**, RIP.
- Mutual redistribution snippets with EIGRP composite metric `10000 100 255 1 1500`.
- NAT verification (`translations` / `statistics` / `running-config | section nat`).
- Three sample extended ACLs (101, 102, 103) on FastEthernet0/0 inbound.
- DHCP relay examples: `39.5.208.62` and `39.5.209.42`.

---

## Architecture

```text
 Network A ── ACL 103 in ── Router 0 ──► TFTP  39.5.209.10
 Network E ── ACL 102 in ── Router 2 ──► Data  39.5.208.74
 Network L ── ACL 101 in ── Router 19 ──► Web  39.5.206.30

          OSPF 1 ◄──redistribute──► EIGRP 11
                    RIP domains as required
          NAT at Internet/edge (verify with show ip nat *)
          DHCP servers at helper targets; ipconfig on PCs
```

Exact router-to-router cabling is in `Project Topology.png` and the `.pkt` file; this README records **every command and ACE** from `qwerty.txt`.

---

## IP plan and ACL map (39.x)

All documented filters sit in **39.0.0.0/8-style** lab space (wildcard `0.1.255.255` on ACL 103 covers a /15-sized chunk of `39.0.0.0`).

| Role | Address | Notes |
|------|---------|--------|
| TFTP server | `39.5.209.10` | Denied from Network A aggregate toward this host |
| Data server | `39.5.208.74` | Denied from host `39.4.0.2` (a PC in E) |
| Web server | `39.5.206.30` | Denied from host `39.5.64.10` (a PC in L) |
| Helper (first note) | `39.5.208.62` | `ip helper-address` on LAN interface |
| Helper (Fa0/0 note) | `39.5.209.42` | Alternate/additional DHCP server |
| Network A source | `39.0.0.0 0.1.255.255` | Wildcard in ACL 103 |
| Network E host | `39.4.0.2` | ACL 102 |
| Network L host | `39.5.64.10` | ACL 101 |

**ACL 103 — Router 0 (Network A → TFTP)**

```text
access-list 103 deny ip 39.0.0.0 0.1.255.255 host 39.5.209.10
access-list 103 permit ip any any
interface FastEthernet0/0   ! toward Network A
 ip access-group 103 in
```

**ACL 102 — Router 2 (one PC in E → data server)**

```text
access-list 102 deny ip host 39.4.0.2 host 39.5.208.74
access-list 102 permit ip any any
interface FastEthernet0/0   ! toward Network E
 ip access-group 102 in
```

**ACL 101 — Router 19 (one PC in L → web server)**

```text
access-list 101 deny ip host 39.5.64.10 host 39.5.206.30
access-list 101 permit ip any any
interface FastEthernet0/0   ! toward Network L
 ip access-group 101 in
```

Each ACE pair is **deny specific + permit any any**. Proof commands: `show access-lists` and `show running-config interface FastEthernet0/0`.

---

## All commands from `qwerty.txt`

Grouped as in the source file (separators `====`). Angle brackets are placeholders.

### Interface, neighbors, protocols, NAT (block 1)

```text
show ip interface brief
show ip ospf neighbor
show ip eigrp neighbors
show ip protocols
show ip route rip
show ip route
show ip nat translations
show ip nat statistics
redistribute ospf 1 metric 10000 100 255 1 1500
show access-lists
```

The `redistribute ospf 1 metric …` line is an **EIGRP** redistribution statement (bandwidth 10000, delay 100, reliability 255, load 1, MTU 1500) used when injecting OSPF into EIGRP.

### OSPF-focused

```text
show ip protocols
show ip ospf
show ip ospf neighbor
show ip route ospf
```

(Repeated a second time in the file for a second OSPF router.)

### EIGRP-focused

```text
show ip protocols
show ip eigrp neighbors
show ip route eigrp
```

### RIP-focused

```text
show ip protocols
show ip rip database
show ip route rip
```

### Running-config slices and mutual redistribution

```text
show running-config | section router ospf
show running-config | section router eigrp
show ip route

router ospf 1
 redistribute eigrp 11 subnets

router eigrp 11
 redistribute ospf 1 metric 10000 100 255 1 1500
```

OSPF process **1** takes EIGRP AS **11** with `subnets` (classless). EIGRP 11 takes OSPF 1 with the five-part default-like metric above.

### DHCP helper (generic LAN)

```text
show running-config interface <LAN-interface>
ip helper-address 39.5.208.62
ipconfig
```

`ipconfig` is for **Windows PCs** in Packet Tracer, not IOS.

### Helper on FastEthernet0/0

```text
show running-config interface FastEthernet0/0
ip helper-address 39.5.209.42
```

### Addressing sanity

```text
show ip interface brief
ipconfig
```

### NAT + ACL 1

```text
show running-config | section nat
show access-lists 1
show ip nat statistics
show ip nat translations
```

ACL **1** here is the typical **standard** list used as a NAT pool match (`access-list 1 permit …`), distinct from extended 101–103.

### Per-ACL proof (end of file)

```text
show access-lists
show running-config interface FastEthernet0/0   (or correct interface)
```

---

## File-by-file

| Path | Description |
|------|-------------|
| `CNET_PROJECT/E_22I-2327.pkt` | Base Packet Tracer topology |
| `CNET_PROJECT/E_22I-2327_Modified.pkt` | Modified / graded variant |
| `CNET_PROJECT/E_22I-2327.zip` | Archive of the project |
| `CNET_PROJECT/qwerty.txt` | Command + ACL + helper checklist (fully transcribed above) |
| `CNET_PROJECT/Project Description.pdf` | Spec |
| `CNET_PROJECT/Project IP Addresses.pdf` | Address spreadsheet/PDF |
| `CNET_PROJECT/Project Topology.png` | Topology drawing |
| `CNET_PROJECT/Project_Rubric.pdf` | Grading rubric |
| `CNET_PROJECT/VLSM and IP planning.pdf` | First VLSM pass |
| `CNET_PROJECT/VLSM and IP planning_new.pdf` | Revised plan |
| `CNET_PROJECT/VLSM and IP planning_new_1.pdf` | Further revision |
| `CNET_PROJECT/Net.docx` | Written report |
| `CNET_PROJECT/mermaid-diagram-2025-12-07-032403.svg` | Diagram export |
| `CNET_PROJECT/mermaid-diagram-2025-12-07-032412.png` | PNG of same day |
| `CNET_PROJECT/mermaid-diagram-2025-12-09-053746.png` | Later diagram |

---

## Inputs and outputs

| I/O | Detail |
|-----|--------|
| In | Device CLI in Packet Tracer; PC `ipconfig` / `ipconfig /renew` |
| Out | Routing tables, neighbor adjacencies, NAT translation table, ACL hit counts, DHCP leases |
| Config in | OSPF 1, EIGRP 11, RIP, `ip nat`, ACLs 1/101/102/103, helper-address |

---

## Tech stack

Cisco Packet Tracer · IOS-like CLI (router/switch) · OSPFv2 · EIGRP · RIP · NAT · extended IP ACLs · DHCP relay · VLSM · Windows PC command `ipconfig`.

---

## Repository structure

```text
CiscoPacket_Topology/
└── CNET_PROJECT/
    ├── E_22I-2327.pkt
    ├── E_22I-2327_Modified.pkt
    ├── E_22I-2327.zip
    ├── qwerty.txt
    ├── Project Description.pdf
    ├── Project IP Addresses.pdf
    ├── Project Topology.png
    ├── Project_Rubric.pdf
    ├── VLSM and IP planning.pdf
    ├── VLSM and IP planning_new.pdf
    ├── VLSM and IP planning_new_1.pdf
    ├── Net.docx
    └── mermaid-diagram-*.svg | *.png
```

---

## Build and run

1. Install **Cisco Packet Tracer** (version that can open these `.pkt` files).
2. Open `E_22I-2327_Modified.pkt` (or the base file).
3. Power on devices; wait for OSPF/EIGRP adjacency.
4. Run the `show` sequence from `qwerty.txt` on each relevant router.
5. On PCs: `ipconfig` and ping servers that should work; confirm ACL-denied pairs fail.
6. Cross-check interface IPs against `Project IP Addresses.pdf` and the latest VLSM PDF.

---

## Usage

**Demo order**

1. `show ip interface brief` on every router — no `down/down` surprises.
2. `show ip ospf neighbor` / `show ip eigrp neighbors` / `show ip protocols`.
3. `show ip route` — OSPF, EIGRP, RIP, and redistributed entries.
4. `show ip nat translations` and `show ip nat statistics`.
5. `show access-lists` — increment matches on the deny ACEs by pinging the blocked pairs.
6. `show running-config interface FastEthernet0/0` — helper-address present.
7. Screenshot neighbor tables and NAT for `Net.docx`.

**After changing redistribution**, always re-check `show ip route` on both border routers (loops and missing subnets are the usual failure).

---

## Constants

| Name | Value |
|------|-------|
| OSPF process | 1 |
| EIGRP AS | 11 |
| EIGRP redistribute metric | 10000 100 255 1 1500 |
| Extended ACLs | 101, 102, 103 |
| NAT ACL (standard) | 1 |
| Typical LAN iface in notes | FastEthernet0/0 |
| TFTP | 39.5.209.10 |
| Data server | 39.5.208.74 |
| Web server | 39.5.206.30 |
| Helpers | 39.5.208.62, 39.5.209.42 |
| File prefix | E_22I-2327 |

---

## Limitations

- `qwerty.txt` mixes **show** commands and **config** snippets; paste config only in config mode.
- Helper addresses appear twice with **different** targets — confirm which DHCP server each LAN uses in the `.pkt`.
- ACL interface `FastEthernet0/0` may not match every router; use the “or correct interface” note.
- Packet Tracer IOS is a subset of real IOS; some `include` filters may differ.
- `.pkt` files are binary — Git diffs are opaque; keep `qwerty.txt` in sync when ACLs change.

---

## Extending

- IPv6 dual-stack parallel to 39.x.
- Failure matrix: `shutdown` a link, time OSPF/EIGRP reconvergence.
- Export a Packet Tracer Activity File for peer grading.
- Document NAT inside/outside interfaces next to ACL 1.
- Add a one-page mermaid legend that lists every 39.x subnet from the latest VLSM PDF.

---

## Author

**Mohammad Rohaan**  
Student ID: **22I-2327**  
GitHub: [rohaan2802](https://github.com/rohaan2802)
