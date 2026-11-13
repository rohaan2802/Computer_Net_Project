# Packet Tracer build comparison

The saved configuration makes [campus-network-dhcp-acl-nat.pkt](../../packet-tracer/campus-network-dhcp-acl-nat.pkt) the strongest candidate. Full rubric compliance remains unverified.

| Saved configuration | Modified | Original | Submitted |
| --- | --- | --- | --- |
| OSPF, EIGRP and RIP processes | Present | Present | Present |
| Mutual redistribution for OSPF/EIGRP, EIGRP/RIP and OSPF/RIP | Present | Present | Absent from the inspected running configurations |
| Extended ACLs 101, 102 and 103 | Present and applied inbound | Present and applied inbound | Absent from the inspected running configurations |
| DHCP 1 and DHCP 2 | Both enabled, with 13 named LAN pools combined | Both disabled | Both disabled |
| DHCP relay entries | Present | Absent from the inspected running configurations | Absent from the inspected running configurations |
| Network G NAT | Configured on Router5 | Configured on Router5 | Configured on Router5 |

Modified contains saved lease records on both DHCP servers. That shows the file contains prior lease state. Live renewal and reachability still need testing.

## Packaging decision

| Build | Filename | Devices | Links | Saved configuration |
| --- | --- | ---: | ---: | --- |
| Main lab | `campus-network-dhcp-acl-nat.pkt` | 82 | 79 | Redistribution, ACLs 101–103, Network G NAT, and both DHCP servers enabled with 13 named LAN pools. |
| Pre-DHCP snapshot | [`routing-acl-nat-before-dhcp.pkt`](../../packet-tracer/history/routing-acl-nat-before-dhcp.pkt) | 82 | 79 | Mutual redistribution, ACLs 101–103 and Network G NAT. Both DHCP servers disabled. Router25 uses a RIP-to-EIGRP seed delay of 10 rather than 0. |
| Early submission snapshot | [`submission-routing-and-nat-draft.pkt`](../../packet-tracer/history/submission-routing-and-nat-draft.pkt) | 78 | 69 | Earlier submission ZIP snapshot. OSPF, EIGRP, RIP and Network G NAT are present. Four boundary routers, mutual redistribution, ACLs 101–103 and enabled DHCP are absent. |

The original and modified files share the same device and cable endpoints. The original carries a different redistribution metric, but the main lab already includes that routing boundary, ACLs and NAT, and adds DHCP. The submission snapshot has four fewer routers and ten fewer links. Its Server0 label differs by one space, and the same connection and address appear in the main lab. Both earlier builds are included in the repository history folder.

## Rubric differences to resolve

The rubric names Router10 as the NAT device. In the saved builds, Router5 owns the Network G gateway at 39.5.184.1/21 and the NAT pool for 100.91.210.19. The device saved as Router10 has no NAT configuration. Compare physical placement against the reference diagram before treating this as a device-role difference or a labeling difference.

The modified file has OSPF area 1 and area 2 connected by area 0 interfaces. The saved area 1-to-backbone and area 2-to-backbone links are on Router27 and Router20 respectively. The rubric describes the boundary using Router4. Verify the intended device mapping, route propagation, and end-to-end reachability against the reference topology.

See the [rubric](../coursework/project-rubric.pdf) and [live verification checklist](lab-checklist.md). Router adjacencies, DHCP renewal, NAT traffic and ACL deny/permit outcomes require live tests. The rubric also includes a separate handwritten VLSM chart.
