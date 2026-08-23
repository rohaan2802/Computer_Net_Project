# CiscoPacket_Topology

Computer Networks project: **Cisco Packet Tracer** topologies (`.pkt`), **VLSM / IP planning** documents, topology diagrams, and verification/command notes covering OSPF, EIGRP, RIP redistribution, NAT, ACLs, and DHCP helper addresses.

**File prefix:** `E_22I-2327`

---

## Overview

This repository packages a CNET project that designs and validates a multi-network enterprise-style lab:

- Packet Tracer binaries: original and modified (`.pkt`) plus zip backup
- Addressing plan PDFs (VLSM iterations)
- Topology PNG / mermaid diagram exports
- `qwerty.txt` - operational checklist (`show` commands, redistribution, ACL examples, helper-address notes)

Addressing in the ACL examples uses an `39.x.x.x` plan with site networks (A, E, L, ...) and shared services (TFTP, data server, web server).

---

## Features

- End-to-end Packet Tracer topology for demo and viva
- VLSM documentation trail (`VLSM and IP planning*.pdf`)
- Routing verification recipes (OSPF / EIGRP / RIP)
- Mutual redistribution snippets (`redistribute ospf` ↔ `redistribute eigrp`)
- Sample extended ACLs denying specific host↔server pairs while permitting the rest
- DHCP relay (`ip helper-address`) reminders per LAN interface

---

## Repository structure

```text
CiscoPacket_Topology/
└── CNET_PROJECT/
    ├── E_22I-2327.pkt
    ├── E_22I-2327_Modified.pkt
    ├── E_22I-2327.zip
    ├── Project Description.pdf
    ├── Project IP Addresses.pdf
    ├── Project Topology.png
    ├── Project_Rubric.pdf
    ├── VLSM and IP planning.pdf
    ├── VLSM and IP planning_new.pdf
    ├── VLSM and IP planning_new_1.pdf
    ├── Net.docx
    ├── mermaid-diagram-*.png | *.svg
    └── qwerty.txt
```

---

## Build / run

1. Install **Cisco Packet Tracer** (version compatible with the `.pkt` files).
2. Open `E_22I-2327_Modified.pkt` (or the base `E_22I-2327.pkt`).
3. Power devices, then verify with CLI commands from `qwerty.txt`, for example:

```text
show ip interface brief
show ip ospf neighbor
show ip eigrp neighbors
show ip route
show ip nat translations
show access-lists
```

4. Cross-check host addressing against `Project IP Addresses.pdf` / VLSM PDFs.

---

## Usage

- Use VLSM PDFs as the source of truth for subnet sizes before changing `.pkt` interfaces.
- Apply ACL examples carefully - they are site-specific (`access-list 101/102/103` patterns in `qwerty.txt`).
- After redistribution changes, re-check `show ip route` on border routers.
- Capture screenshots of neighbor tables and NAT translations for the report (`Net.docx` / description PDF).

---

## Extending

- Add IPv6 dual-stack parallel addressing.
- Document a failure-test matrix (link shut → reconvergence time).
- Export Packet Tracer activity file for peer grading.
- Keep `qwerty.txt` in sync whenever ACL numbers or helper addresses change.

---

## License

Academic networking project - Packet Tracer is subject to Cisco's licensing terms.
