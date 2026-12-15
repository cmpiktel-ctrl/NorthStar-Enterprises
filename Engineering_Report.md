# NorthStar Enterprises — engineering record
December 15, 2026 | Network complete; portfolio review draft

## Accomplishments by milestone

| Milestone | Implementation and evidence |
|---|---|
| 1 — Design | Three-tier campus, redundant edges and ISP paths, interface register, VLSM for 387 planned users and separate voice networks. Final topology has 43 devices and 56 physical links according to the register. |
| 2 — Baseline | Hostnames, interface descriptions, local administrative authentication, banners, timeouts, unused port shutdown and configuration backups. |
| 3 — Switching | Twelve operational VLANs plus native 999; static trunks and restricted VLAN lists; DTP disabled; distribution L2 LACP; Rapid PVST+ root placement; access uplink failure tests on all six switches. |
| 4 — Routing | Nine routed internal networks, core L3 LACP, inter-VLAN routing, OSPFv2 area 0; both distribution switches advertise passive SVIs. |
| 5 — Availability | HSRPv2 with preferred active aligned to STP root; distribution failure and representative gateway preemption tests; dual active edge default routes and IPv4 WAN/edge failure tests. |
| 6 — Services | Ten DHCP pools, twenty relay configurations, DNS, authenticated NTP on twelve devices, IPv4 SSH, web and email servers, ten email clients. |
| 7 — Security | Four IPv4 ACL policies on both DSWs; DHCP snooping and DAI configuration; sticky port security; IT-only IPv4 SSH; dual-edge PAT; five static printers with reserved DHCP addresses. |
| 8 — Dual stack | Twelve IPv6 VLAN prefixes and nine transit prefixes; OSPFv3; ten SLAAC PCs; four static IPv6 servers; five AAAA records; six dual-stack management SVIs; IPv6 HSRP; native IPv6 WAN; four IPv6 ACLs on both DSWs; selective LLDP/CDP. |
| 9 — Verification | Final representative regression checklist completed by user; final screenshots independently reviewed for topology, all 48 HSRP states and nine FULL adjacencies per protocol. Master saved as Northstar_Enterprise_Network_Complete.pkt. |

## Troubleshooting record

| Problem | Diagnosis / action | Outcome |
|---|---|---|
| Administrative lockout | Recovered access and standardized local credentials | Resolved; secrets excluded from documentation |
| Edge port limitations | Revised router topology and interface plan | Dual 2911 edges with routed WAN interfaces |
| VLSM capacity | Accounted for gateway overhead and voice networks; expanded allocation to /21 | Final addressing plan |
| EtherChannel mismatch | Compared member and logical allowed VLAN lists | Corrected Po2 VLAN60 mismatch |
| Native VLAN / STP warnings | Static trunks, DTP disabled, restart | Warnings cleared; exact simulator cause unconfirmed |
| Unexpected STP path | Reviewed root roles and cycled access uplink | Intended root path restored |
| Port security violations | Isolated phone and PC; increased maximum from two to three | Stable secure-up; unauthorized MAC shutdown tested; counting cause unconfirmed |
| WAN return routing | Corrected static routes and addressing typos | IPv4 reachability restored |
| Default route preference | Tested AD and OSPF cost changes | Adopted dual active ECMP rather than unsupported preference tuning |
| Unsaved edge config | Restored missing default and origination | Connectivity recovered; saved configurations |
| NTP synchronization | Reviewed key association, packet exchange and clocks | Twelve synchronized clients; exact transient cause unconfirmed |
| Email address validation | Changed mail domain from .example to .test | Client accepted addresses; cause unconfirmed |
| ACL persistence | Updated Packet Tracer to 9.0.1, recreated matching names; tested surviving DSW in temporary copy | Independent IPv4 enforcement observed |
| DHCP APIPA | Simulation identified ACL denial of 169.254/16 DHCP discovery | Narrow DHCP exception restored leases |
| IT troubleshooting ACL | Simulation identified unexpected ingress echo filtering | Added IT echo exception to IPv4 departmental ACLs |
| Printer connectivity | Corrected access VLAN and reserved last usable address | Five printers reachable; printing not tested |
| DAI static printers | ARP ACL syntax unavailable; trusted printer ports | Explicit security tradeoff; negative DAI test forwarded ARP |
| PAT interface selection | Corrected inside/outside assignments | ICMP translations on both edges for all five data subnets |
| OSPFv3 missing routes | FULL neighbors but incomplete RIB; reviewed LSDB, RIDs and return path; changed eight physical links to point-to-point and reopened saved lab | Routes restored; Po1 remains broadcast; no confirmed bug ID |
| IPv6 management SDM | Enabled dual-stack SDM and reloaded switches | Six management SVIs operational |
| IPv6 HSRP group collision | Separate IPv4/IPv6 groups; moved HR 630→830 and IT 650→850 | Final active/standby states correct |
| HSRP tracking | IPv4 decrement noncumulative; IPv6 tracking vanished after reload | Limitations retained; no claim of dual-uplink protection |
| IPv6 ASW gateway | Link-local virtual next-hop route syntax rejected | Static global next hop via DSW1 retained |
| IPv6 WAN failover | Edge1 failure left unusable OSPFv3 default; manually withdrew origination | Recovery successful manually; Edge2 failure automatic; root cause unconfirmed |
| IPv6 ACL syntax | Simulator rejected three named ICMP types; adapted templates | Representative tests passed; broader ICMP allowances and incomplete error handling documented |
| IPv6 SSH | Authorized session closed even after removing IPv6 VTY ACL | Deferred; experimental ACL removed; cause unconfirmed |
| Phone provisioning | Disabling CDP prevented voice address acquisition | Retained CDP only on phone-facing ports; all ten voice addresses verified |

## Verification boundaries and design tradeoffs

- 304 departmental ACEs across both stacks and both distribution switches; representative tests are not exhaustive security testing. IT, servers, management and voice VLANs lack equivalent inbound departmental ACLs. Same-VLAN traffic bypasses routed SVI ACLs. TCP established matching is not stateful. IPv6 control traffic exceptions are broad; named packet-too-big and parameter-problem rules were not accepted. WAN infrastructure prefixes are not covered by the internal /48 deny.
- DHCP snooping bindings observed, but rogue DHCP negative testing not performed. DAI configured, negative test did not demonstrate enforcement; trusted printer ports bypass inspection.
- IPv4 PAT tested with ICMP; no session preservation or real Internet. IPv6 uses native routing, not NAT66. IPv6 WAN automatic failover only demonstrated for Edge2 failure; ISP1 loopback is a single simulated destination.
- All final HSRP states correct; representative failover only. IPv6 tracking not retained. ASW management IPv6 gateway is not redundant. Servers and their access switch remain single points of failure. No call control, actual printing or independent IPv6 email/NTP tests.
- SSH1 verified for IPv4; IPv6 SSH restrictions removed. Legacy MD5/type 5 and type 7 obfuscation are not production security recommendations; stronger supported hashing and secure mail protocols would be used in real deployments.
- Wireless, automation, SNMP, syslog, ZBF, and further IPv6 first-hop controls deferred. No claim of complete CCNA blueprint coverage.

## Evidence and authorship

Final topology and routing/gateway screenshots accompany this report. Other results derive from the user's reported tests and project review history; the final .pkt was not independently opened for this documentation pass. The user performed configuration and testing. ChatGPT was used as a project manager, used for planning and tracking milestones, review, and documentation.
