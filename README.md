# PTC Inc. Multi‑Site Network Design – Cisco Packet Tracer

## Project Overview
This project simulates the **WAN connectivity** between two offices (HQ in New York and Branch in London) for PTC Inc. It demonstrates VLAN segmentation, inter‑VLAN routing, OSPF dynamic routing, and a serial WAN link.

## Technologies & Protocols Used
- **Routing:** OSPF (dynamic), inter‑VLAN routing (router‑on‑a‑stick)
- **Switching:** VLAN 10 (Sales), VLAN 20 (Engineering), VLAN 100 (Servers)
- **WAN:** Serial HDLC link between routers
- **IPv4 Addressing:** `10.10.0.0/16` (HQ), `192.168.1.0/24` (Branch)

## Device Configuration Summary
| Location | Device | Key Configuration |
|----------|--------|--------------------|
| HQ | Router A | Subinterfaces (`.10`, `.20`, `.100`), OSPF |
| HQ | Switch A | VLANs 10,20,100; trunk to router |
| Branch | Router B | LAN `192.168.1.0/24`, OSPF |
| Branch | Switch B | Flat LAN, no VLANs |

## IP Addressing Plan
| Device | IP Address | VLAN / Interface |
|--------|------------|------------------|
| PC0 (Sales) | `10.10.10.2` | VLAN 10 |
| PC1 (Engineering) | `10.10.20.2` | VLAN 20 |
| Server | `10.10.100.2` | VLAN 100 |
| PC2 (Branch) | `192.168.1.10` | Native VLAN |

## Testing & Verification
- PC0 can ping PC1 (different VLANs, routed)
- PC0 can ping PC2 (London) via OSPF
- PC2 can ping HQ server
- `show ip route` on both routers shows OSPF routes

## How to Run This Project
1. Install Cisco Packet Tracer.
2. Download `PTC_Network_Design.pkt`.
3. Open the file and use **Realtime** mode.
4. To verify OSPF, check the routing tables on each router.

## Files Included
- `PTC_Network_Design.pkt`

## Learning Outcomes
- Designing a hierarchical campus network
- Configuring VLANs and trunking
- Implementing inter‑VLAN routing (router‑on‑a‑stick)
- Establishing OSPF across a WAN link
- Documenting a medium‑scale enterprise design

## Author
Muhammad Wajhi Ul Hassan – HND in Digital Technologies
