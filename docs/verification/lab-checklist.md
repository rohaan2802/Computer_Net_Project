# Packet Tracer verification checklist

Open the [main campus build](../../packet-tracer/campus-network-dhcp-acl-nat.pkt) in Realtime mode. Use these steps to record results for the build you are reviewing.

| Scenario | Test | Evidence to collect |
| --- | --- | --- |
| Interfaces | Check assigned IPs, masks, and link state before any cross-block test. | Output from show ip interface brief and the relevant interface configuration |
| Local routing | Check neighbors in each OSPF and EIGRP block and learned prefixes in the RIP blocks. | Neighbor entries and matching routes |
| Redistribution | Pick a destination LAN across each boundary. Check both route tables before testing in both directions. | Remote prefix, next hop, routing source, ping or Simulation event |
| Upper-row DHCP | Switch a representative client in each upper routing block to DHCP. | Address, mask, gateway, and matching DHCP 2 pool |
| Lower-row DHCP | Repeat for representative clients in lower RIP and OSPF area 2. | Address, mask, gateway, and matching DHCP 1 pool |
| NAT | Generate traffic from Network G across Router 10. Check the inside and outside interfaces and inspect translations while traffic is active. | NAT statistics and relevant translation entry |
| ACL 103 | Compare Network A to TFTP with an allowed source to the same host. | Deny counter and allowed control result |
| ACL 102 | Compare 39.4.0.2 to the Data host with a different source in Network E. | Deny counter and allowed control result |
| ACL 101 | Compare 39.5.64.10 to the Web host with a different source in Network L. | Deny counter and allowed control result |

For a failed DHCP check, inspect the helper address on the client-facing router interface, then check the route back to the client subnet. For an ACL check, establish that an allowed source can reach the same server so an unrelated routing failure cannot be mistaken for a working deny rule. The course brief treats the three servers as destination hosts. Test host reachability without assuming application services are running.

The [original IOS notes](original-cli-notes.txt) include the sample redistribution, helper, and ACL commands.
