<div align="center">

# Cisco Packet Topology

**Multi-protocol routing, VLSM, and network services in Cisco Packet Tracer**

Computer Networks · CL-3001 · Fall 2025

[![Packet Tracer 8.2.2+](assets/badges/packet-tracer.svg)](packet-tracer/README.md)
[![IPv4 13 LANs](assets/badges/addressing.svg)](#addressing-and-vlsm)
[![Routing 5 blocks](assets/badges/routing.svg)](#routing-and-redistribution)
[![Services DHCP / NAT / ACL](assets/badges/services.svg)](#dhcp-nat-and-access-controls)
[![Gallery 24 captures](assets/badges/gallery.svg)](#screenshots)
[![Download Packet Tracer lab](assets/badges/download.svg)](https://github.com/rohaan2802/CiscoPacket_Topology/raw/refs/heads/main/packet-tracer/campus-network-dhcp-acl-nat.pkt)

</div>

---

## Live Links

| What | Link |
| --- | --- |
| Repository | [https://github.com/rohaan2802/CiscoPacket_Topology](https://github.com/rohaan2802/CiscoPacket_Topology) |
| Website (GitHub Pages) | [https://rohaan2802.github.io/CiscoPacket_Topology/](https://rohaan2802.github.io/CiscoPacket_Topology/) |
| Main lab download | [https://github.com/rohaan2802/CiscoPacket_Topology/raw/refs/heads/main/packet-tracer/campus-network-dhcp-acl-nat.pkt](https://github.com/rohaan2802/CiscoPacket_Topology/raw/refs/heads/main/packet-tracer/campus-network-dhcp-acl-nat.pkt) |

The Pages URL becomes available after deployment.

## Table of Contents

1. [Live Links](#live-links)
2. [Overview](#overview)
3. [What's Inside](#whats-inside)
4. [Addressing and VLSM](#addressing-and-vlsm)
5. [Routing and Redistribution](#routing-and-redistribution)
6. [DHCP NAT and Access Controls](#dhcp-nat-and-access-controls)
7. [Packet Tracer Build Specifications](#packet-tracer-build-specifications)
8. [Open the Lab](#open-the-lab)
9. [Network Walkthrough](#network-walkthrough)
10. [Verification Checklist](#verification-checklist)
11. [Lab Download](#lab-download)
12. [Folder Structure](#folder-structure)
13. [Screenshots](#screenshots)
14. [About the Author](#about-the-author)

## Overview

A Fall 2025 Computer Networks lab that connects five routing blocks in Cisco Packet Tracer. The project combines a VLSM plan for 13 labeled LANs, route redistribution, two DHCP servers, NAT, and three extended ACL scenarios.

[![Complete reference topology](assets/screenshots/01-reference-topology.png)](assets/diagrams/reference-topology.png)

## What's Inside

| Resource | Open |
| --- | --- |
| Main campus lab | [campus-network-dhcp-acl-nat.pkt](packet-tracer/campus-network-dhcp-acl-nat.pkt) |
| Build descriptions | [README.md](packet-tracer/README.md) |
| Project brief | [project-brief.pdf](docs/coursework/project-brief.pdf) |
| Evaluation rubric | [project-rubric.pdf](docs/coursework/project-rubric.pdf) |
| Source folder coverage | [source-inventory.md](docs/source-inventory.md) |
| Original IP address sheet | [project-ip-addresses.pdf](docs/coursework/project-ip-addresses.pdf) |
| Assignment inputs | [assignment.md](docs/addressing/assignment.md) |
| Subnet plan (Word) | [subnet-plan.docx](docs/addressing/subnet-plan.docx) |
| Subnet plan (CSV) | [subnets.csv](docs/addressing/subnets.csv) |
| Reference topology | [reference-topology.png](assets/diagrams/reference-topology.png) |
| VLSM diagram (SVG) | [vlsm-tree.svg](assets/diagrams/vlsm-tree.svg) |
| VLSM diagram (PNG) | [vlsm-tree.png](assets/diagrams/vlsm-tree.png) |
| Detailed address map | [address-map.png](assets/diagrams/address-map.png) |
| Step-by-step lab checks | [lab-checklist.md](docs/verification/lab-checklist.md) |
| Original CLI notes | [original-cli-notes.txt](docs/verification/original-cli-notes.txt) |
| File provenance | [source-inventory.md](docs/source-inventory.md) |

## Addressing and VLSM

The assigned address 39.54.43.32/8 belongs to 39.0.0.0/8. The plan allocates the largest host requirements first. Each subnet has at least 2^h − 2 usable addresses for h host bits. For example, Network I needs 8 usable addresses and gets 39.5.206.0/28 with 14 usable. This table covers the labeled LANs. Transit links and server segments are documented in the address map.

| Net | Network Address | Prefix | Mask | 1st Usable | Last Usable | Broadcast | Req Hosts | Max Hosts |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| A | 39.0.0.0 | /15 | 255.254.0.0 | 39.0.0.1 | 39.1.255.254 | 39.1.255.255 | 112032 | 131070 |
| F | 39.2.0.0 | /15 | 255.254.0.0 | 39.2.0.1 | 39.3.255.254 | 39.3.255.255 | 111176 | 131070 |
| E | 39.4.0.0 | /16 | 255.255.0.0 | 39.4.0.1 | 39.4.255.254 | 39.4.255.255 | 54856 | 65534 |
| B | 39.5.0.0 | /18 | 255.255.192.0 | 39.5.0.1 | 39.5.63.254 | 39.5.63.255 | 13074 | 16382 |
| L | 39.5.64.0 | /18 | 255.255.192.0 | 39.5.64.1 | 39.5.127.254 | 39.5.127.255 | 10832 | 16382 |
| M | 39.5.128.0 | /19 | 255.255.224.0 | 39.5.128.1 | 39.5.159.254 | 39.5.159.255 | 6363 | 8190 |
| C | 39.5.160.0 | /20 | 255.255.240.0 | 39.5.160.1 | 39.5.175.254 | 39.5.175.255 | 2832 | 4094 |
| D | 39.5.176.0 | /21 | 255.255.248.0 | 39.5.176.1 | 39.5.183.254 | 39.5.183.255 | 1758 | 2046 |
| G | 39.5.184.0 | /21 | 255.255.248.0 | 39.5.184.1 | 39.5.191.254 | 39.5.191.255 | 1331 | 2046 |
| N | 39.5.192.0 | /21 | 255.255.248.0 | 39.5.192.1 | 39.5.199.254 | 39.5.199.255 | 1070 | 2046 |
| H | 39.5.200.0 | /22 | 255.255.252.0 | 39.5.200.1 | 39.5.203.254 | 39.5.203.255 | 744 | 1022 |
| J | 39.5.204.0 | /23 | 255.255.254.0 | 39.5.204.1 | 39.5.205.254 | 39.5.205.255 | 356 | 510 |
| I | 39.5.206.0 | /28 | 255.255.255.240 | 39.5.206.1 | 39.5.206.14 | 39.5.206.15 | 8 | 14 |

## Routing and Redistribution

The assignment places OSPF, EIGRP, and RIP in separate routing blocks. Border routers exchange routes between these blocks. Check routes and traffic in both directions across each boundary. The original Router 1 example uses OSPF process 1 and the EIGRP seed metric 10000 100 255 1 1500.

| Block | Routing protocol | DHCP source |
| --- | --- | --- |
| Upper left | OSPF area 1 | DHCP 2 |
| Upper middle | EIGRP AS 11 | DHCP 2 |
| Upper right | RIP | DHCP 2 |
| Lower left | RIP | DHCP 1 |
| Lower right | OSPF area 2 | DHCP 1 |

### Redistribution boundaries

| Router | Side one | Side two |
| --- | --- | --- |
| Router 1 | OSPF area 1 | EIGRP 11 |
| Router 2 | EIGRP 11 | RIP |
| Router 3 | OSPF area 1 | RIP |
| Router 4 | OSPF area 1 | OSPF area 2 |

## DHCP NAT and Access Controls

DHCP 2 serves the upper row from the EIGRP block, while DHCP 1 serves the lower RIP and OSPF area 2 blocks. The original notes list relay targets 39.5.208.62 and 39.5.209.42. Verify the target and gateway for each client LAN in the selected build. Network G uses Router 10 for NAT. The assigned translation address in the coursework notes is 100.91.210.19.

The lab brief treats the Web, Data, and TFTP servers as target hosts. The notes show inbound FastEthernet ACL examples with a targeted deny followed by a permit for other IP traffic. Use an allowed source as a control and inspect the matched rule counter.

| ACL | Router in notes | Denied source | Destination |
| --- | --- | --- | --- |
| 103 | Router 0 | Network A / 39.0.0.0/15 | TFTP / 39.5.209.10 |
| 102 | Router 2 | Network E PC / 39.4.0.2 | Data / 39.5.208.74 |
| 101 | Router 19 | Network L PC / 39.5.64.10 | Web / 39.5.206.30 |

## Packet Tracer Build Specifications

The main build has 82 devices and 79 links, route redistribution, ACLs 101–103, Network G NAT and both DHCP servers enabled with 13 named LAN pools. Saved configuration identifies it as the most complete of the three. Live rubric checks remain outstanding.

| Build | Filename | Devices | Links | Saved configuration |
| --- | --- | ---: | ---: | --- |
| Main lab | `campus-network-dhcp-acl-nat.pkt` | 82 | 79 | Redistribution, ACLs 101–103, Network G NAT, and both DHCP servers enabled with 13 named LAN pools. |
| Pre-DHCP snapshot | [`routing-acl-nat-before-dhcp.pkt`](packet-tracer/history/routing-acl-nat-before-dhcp.pkt) | 82 | 79 | Mutual redistribution, ACLs 101–103 and Network G NAT. Both DHCP servers disabled. Router25 uses a RIP-to-EIGRP seed delay of 10 rather than 0. |
| Early submission snapshot | [`submission-routing-and-nat-draft.pkt`](packet-tracer/history/submission-routing-and-nat-draft.pkt) | 78 | 69 | Earlier submission ZIP snapshot. OSPF, EIGRP, RIP and Network G NAT are present. Four boundary routers, mutual redistribution, ACLs 101–103 and enabled DHCP are absent. |

The two earlier snapshots are available under Packet Tracer History. See the [configuration comparison](docs/verification/build-comparison.md) for the rubric differences.

## Open the Lab

1. Use Cisco Packet Tracer 8.2.2 or later, as required by the project brief.
2. Open campus-network-dhcp-acl-nat.pkt first. The two older builds are cataloged below.
3. Allow initial link and protocol convergence in Realtime mode. Inspect interfaces and local routes before testing a remote path.
4. Test one item at a time. Use Simulation mode to follow a failing packet, and keep a separate copy if you change settings.

[Download the main topology](packet-tracer/campus-network-dhcp-acl-nat.pkt) · [Compare available builds](packet-tracer/README.md)

## Network Walkthrough

### Addressing a host

The 13 labeled LANs use masks from /15 through /28. For a LAN with a static host, choose an unused address in its usable range and use the attached router interface as its gateway. The original addressing plan gives Router0–Server0 as a separate /30 example: router 39.5.206.17, server 39.5.206.18, broadcast 39.5.206.19.

### Tracing a route between blocks

Look for local routes first, then check a remote LAN prefix at the boundary. The saved configuration uses Router24 for OSPF/EIGRP, Router25 for EIGRP/RIP, and Router26 for OSPF/RIP. Router27 connects OSPF area 1 to area 0, and Router20 connects area 2 to area 0.

### Following a DHCP request

Start on the client-facing interface. Check the relay address, the route to the DHCP server, and the pool for that LAN. Compare the lease address, mask, and gateway with the VLSM table. The saved build has 13 named LAN pools across DHCP 1 and DHCP 2.

### Checking the Network G NAT path

Network G uses 39.5.184.0/21. The saved build uses 39.5.184.1 as its gateway and 100.91.210.19 as its NAT pool address. Generate traffic across the inside and outside interfaces, then inspect translations while traffic is active. The NAT configuration is on Router5 in this build. The rubric names Router10.

### Proving an ACL is doing the blocking

Test the documented denied pair and an allowed source to the same destination. Check that the deny rule counter increases for the first test. An unreachable server alone cannot distinguish an ACL deny from a routing problem.

### Reading the project evidence

The reference topology and address maps show the intended design. The build comparison records findings from saved configurations. Live adjacency, lease renewal, translation and allow/deny results still need to be recorded in Packet Tracer.

[Saved build comparison](docs/verification/build-comparison.md) · [Original IOS notes](docs/verification/original-cli-notes.txt)

## Verification Checklist

| Check | Command | Expected observation |
| --- | --- | --- |
| Interfaces | show ip interface brief | Confirm intended links have addresses and are up. |
| OSPF | show ip ospf neighbor | Check adjacencies inside the assigned domain. |
| EIGRP | show ip eigrp neighbors | Check AS 11 neighbors on relevant links. |
| RIP | show ip rip database | Check learned prefixes and compare with the route table. |
| Redistribution | show ip protocols / show ip route | Check a remote LAN prefix in each direction, then test reachability. |
| DHCP relay | ipconfig | Renew or request a lease and compare the IP, mask, and gateway with the subnet plan. |
| NAT | show ip nat translations | Generate traffic from Network G and check for a matching translation on Router 10. |
| ACLs | show access-lists | Try each documented deny pair, then an allowed control pair. Check the relevant counters. |

These are verification steps and expected observations. The gallery includes the supplied diagrams, extracted document pages, and command references. Live forwarding results require opening and running the simulation.

## Lab Download

Download [campus-network-dhcp-acl-nat.pkt](packet-tracer/campus-network-dhcp-acl-nat.pkt) and open it in Packet Tracer.

## Folder Structure

~~~text
CiscoPacket_Topology/
├── packet-tracer/         Main campus lab, build guide, and history/
├── docs/
│   ├── addressing/        Assignment row, subnet CSV, original Word plan
│   ├── coursework/        Fall 2025 brief and evaluation rubric
│   ├── verification/       Original IOS command notes
│   └── source-inventory.md
├── assets/
│   ├── diagrams/           Reference topology and addressing diagrams
│   ├── screenshots/        24 consistent project captures
│   ├── badges/             Local badges for the README and webpage
│   ├── css/
│   └── js/
├── index.html              GitHub Pages entry point
└── README.md
~~~

## Screenshots

All 24 previews use a consistent **16:10** frame and link to the full **1440 × 900** captures. Tables and configuration examples highlight the values needed for each check. Choose a number to jump to its caption, then select the image to inspect the full resolution.

| Topic | Captures |
| --- | --- |
| Topology | [01](#complete-reference-topology) · [02](#ospf-area-1-block) · [03](#eigrp-as-11-block) · [04](#upper-rip-block) · [05](#lower-rip-block) · [06](#ospf-area-2-block) · [07](#routing-boundaries-across-the-top-row) |
| VLSM and addressing | [08](#vlsm-allocation-tree) · [09](#lan-wan-and-server-address-map) · [10](#larger-labeled-lans) · [11](#mid-size-labeled-lans) · [12](#smaller-labeled-lans) · [13](#vlsm-calculation-for-network-i) |
| Routing | [14](#routing-protocol-map) · [15](#redistribution-boundary-routers) · [16](#routing-verification-commands) |
| DHCP, NAT, and ACLs | [17](#dhcp-placement-and-relay-checks) · [18](#router-10-nat-checks) · [19](#acl-103-for-the-tftp-host) · [20](#acl-102-for-the-data-host) · [21](#acl-101-for-the-web-host) |
| Coursework and builds | [22](#project-brief-and-routing-requirements) · [23](#evaluation-rubric) · [24](#packet-tracer-build-inventory) |

### Complete reference topology

[![Complete reference topology](assets/thumbs/01-reference-topology.webp)](assets/screenshots/01-reference-topology.png)

The supplied topology shows the five routing blocks and shared routers.

### OSPF area 1 block

[![OSPF area 1 block](assets/thumbs/02-ospf-area-1.webp)](assets/screenshots/02-ospf-area-1.png)

Enlarged detail of the supplied reference topology.

### EIGRP AS 11 block

[![EIGRP AS 11 block](assets/thumbs/03-eigrp-11.webp)](assets/screenshots/03-eigrp-11.png)

Enlarged detail of the supplied reference topology.

### Upper RIP block

[![Upper RIP block](assets/thumbs/04-upper-rip.webp)](assets/screenshots/04-upper-rip.png)

Enlarged detail of the supplied reference topology.

### Lower RIP block

[![Lower RIP block](assets/thumbs/05-lower-rip.webp)](assets/screenshots/05-lower-rip.png)

Enlarged detail of the supplied reference topology.

### OSPF area 2 block

[![OSPF area 2 block](assets/thumbs/06-ospf-area-2.webp)](assets/screenshots/06-ospf-area-2.png)

Enlarged detail of the supplied reference topology.

### Routing boundaries across the top row

[![Routing boundaries across the top row](assets/thumbs/07-routing-boundaries.webp)](assets/screenshots/07-routing-boundaries.png)

Enlarged detail of the supplied reference topology.

### VLSM allocation tree

[![VLSM allocation tree](assets/thumbs/08-vlsm-tree.webp)](assets/screenshots/08-vlsm-tree.png)

Original project diagram shown in full within the frame.

### LAN, WAN and server address map

[![LAN, WAN and server address map](assets/thumbs/09-address-map.webp)](assets/screenshots/09-address-map.png)

Original project diagram shown in full within the frame.

### Larger labeled LANs

[![Larger labeled LANs](assets/thumbs/10-large-lans.webp)](assets/screenshots/10-large-lans.png)

Address and capacity values from the original subnet plan.

### Mid-size labeled LANs

[![Mid-size labeled LANs](assets/thumbs/11-middle-lans.webp)](assets/screenshots/11-middle-lans.png)

Address and capacity values from the original subnet plan.

### Smaller labeled LANs

[![Smaller labeled LANs](assets/thumbs/12-small-lans.webp)](assets/screenshots/12-small-lans.png)

Address and capacity values from the original subnet plan.

### VLSM calculation for Network I

[![VLSM calculation for Network I](assets/thumbs/13-vlsm-example.webp)](assets/screenshots/13-vlsm-example.png)

The 8-host requirement fits in a /28. The next free block begins at 39.5.206.16.

### Routing protocol map

[![Routing protocol map](assets/thumbs/14-domains.webp)](assets/screenshots/14-domains.png)

Protocol placement specified by the lab brief.

### Redistribution boundary routers

[![Redistribution boundary routers](assets/thumbs/15-redistribution.webp)](assets/screenshots/15-redistribution.png)

Routing boundaries from the saved configuration.

### Routing verification commands

[![Routing verification commands](assets/thumbs/16-routing-checks.webp)](assets/screenshots/16-routing-checks.png)

Command reference from the project notes.

### DHCP placement and relay checks

[![DHCP placement and relay checks](assets/thumbs/17-dhcp.webp)](assets/screenshots/17-dhcp.png)

The coursework splits client allocation by row. Check helper placement on the selected build.

### Network G NAT path

[![Network G NAT path](assets/thumbs/18-nat.webp)](assets/screenshots/18-nat.png)

Saved NAT settings for Network G, plus the command for checking live translations.

### ACL 103 for the TFTP host

[![ACL 103 for the TFTP host](assets/thumbs/19-acl-103.webp)](assets/screenshots/19-acl-103.png)

Example from the original notes for Router 0. The last rule permits other IP traffic.

### ACL 102 for the Data host

[![ACL 102 for the Data host](assets/thumbs/20-acl-102.webp)](assets/screenshots/20-acl-102.png)

Example from the original notes for Router 2. The last rule permits other IP traffic.

### ACL 101 for the Web host

[![ACL 101 for the Web host](assets/thumbs/21-acl-101.webp)](assets/screenshots/21-acl-101.png)

Example from the original notes for Router 19. The last rule permits other IP traffic.

### Project brief and routing requirements

[![Project brief and routing requirements](assets/thumbs/22-project-brief.webp)](assets/screenshots/22-project-brief.png)

Summary of the supplied course document. Open the source PDF for the full text.

### Evaluation rubric

[![Evaluation rubric](assets/thumbs/23-evaluation-rubric.webp)](assets/screenshots/23-evaluation-rubric.png)

Summary of the supplied course document. Open the source PDF for the full text.

### Packet Tracer build inventory

[![Packet Tracer build inventory](assets/thumbs/24-packet-tracer-builds.webp)](assets/screenshots/24-packet-tracer-builds.png)

Main download and two historical snapshots compared by role.

## About the Author

I’m Mohammad Rohaan, a computer science student and the author of this Fall 2025 Computer Networks project (CL-3001, Section E). I used Cisco Packet Tracer to work through subnet planning, routing between protocol domains, and verification of DHCP, NAT, and access policies.

[GitHub profile](https://github.com/rohaan2802)

The brief, reference topology, and rubric are the supplied course materials.
