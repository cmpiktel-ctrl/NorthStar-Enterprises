# NorthStar Enterprises

A personal Cisco Packet Tracer enterprise networking project completed December 15, 2026, after earning my CCNA. NorthStar is a fictional company with a planned population of 387 users across five departments. The lab contains 43 simulated devices, not 387 live endpoints.

## Architecture and implementation

- Redundant three-tier campus: two core switches, two distribution switches, six access switches, two edge routers and two simulated ISP routers.
- Twelve operational VLANs plus native VLAN 999; IPv4 VLSM from 10.10.0.0/21 and IPv6 /64 networks from 2001:DB8:10::/48.
- Static 802.1Q trunks, Rapid PVST+, Layer 2 and Layer 3 LACP EtherChannels, dual-stack HSRPv2 and single-area OSPFv2/OSPFv3.
- Central DHCP, DNS, authenticated NTP, internal HTTP/HTTPS and SMTP/POP3; ten PCs, ten phones, five printers and four servers.
- Departmental IPv4 and IPv6 ACLs on both distribution switches, IT-only IPv4 SSH, sticky port security, DHCP snooping, DAI configuration, dual-edge PAT and selective LLDP/CDP.

## Verification

Final steady-state screenshots show nine full adjacencies per routing protocol and 48 HSRP instance states across both distribution switches. Representative final tests covered external IPv4/IPv6 reachability, departmental isolation, DHCP, DNS, HTTPS, email, printer reachability and IPv4 SSH restrictions. Earlier tests covered access uplink loss, distribution failure and IPv4 edge/WAN failure. IPv6 WAN failover was only partially automatic.

## Repository guide

- `index.html`: standalone portfolio website and technical evidence.
- `NorthStar_Master_Network_Documentation_Final.xlsx`: operational reference.
- `Engineering_Report.md`: accomplishments, troubleshooting and limitations.
- `evidence/`: selected final topology, HSRP and OSPF screenshots.

The original Packet Tracer master is retained privately until credentials and configuration contents have been reviewed and sanitized. This review package is not yet approved for public release.

## Limitations

This is a simulation, not a production network. No real Internet, voice calling, redundant application servers or stateful NAT failover. DAI enforcement was not demonstrated; IPv6 SSH restrictions were deferred; IPv6 HSRP tracking did not persist. One IPv6 WAN failure direction required manual recovery. Legacy authentication and mail protocols reflect simulator constraints. See the engineering report for details.

## My role

I configured and tested the devices myself. ChatGPT was used as a project manager, used for planning and tracking milestones, review, and documentation.
