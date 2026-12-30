# Two Sites. One Network. Smarter Access Control.
In this project, I designed and configured a two-site network using **Cisco Packet Tracer**, connecting the **Headquarters (HQ)** and **Branch** networks.
## Topology
![Topology](images/1-topology.jpg)

## IP Addressing Summary
| Segment | Network | Gateway / Interfaces |
| :--- | :--- | :--- |
| HQ LAN | `192.168.100.0/24` | HQ Gi0/0: `192.168.100.1` / Server-HQ: `192.168.100.10` |
| Branch LAN | `192.168.200.0/24` | Branch Gi0/0: `192.168.200.1` / PC-Branch: `192.168.200.10` |
| HQ–Branch WAN | `172.16.0.0/30` | HQ Gi0/1: `172.16.0.1` / Branch Gi0/1: `172.16.0.2` |
| ISP Edge | `203.0.113.0/30` | HQ Gi0/2: `203.0.113.1` / ISP: `203.0.113.2` |

## Key Implementations
- **OSPF Routing:** Dynamic routing between HQ and Branch, with a default route advertised from HQ (`O*E2` on Branch).
- **PAT (NAT Overload):** Allowing both LANs to share a single public IP address (`203.0.113.1`).
- **Extended ACL (`BLOCK-WEB-HQ`):** Restricting HTTP/HTTPS access to the HQ server while allowing ICMP traffic.

## Verification & Testing
### 1. End-to-End Connectivity (ICMP)
![Ping Verification](images/2-ping-ok.png)

### 2. HTTP Access Blocked by Extended ACL
![HTTP Blocked](images/3-http-blocked.jpg)

### 3. HQ NAT Translations & Routing Table
![HQ NAT and Route](images/4-hq-nat-route.jpg)

### 4. Branch ACL Match Counters & Routing Table
![Branch ACL and Route](images/5-branch-acl-route.jpg)

## Key Takeaway
Network connectivity is only the beginning. Good network design also requires proper traffic management, access control, and thorough verification.

> Lab file: [`lab3-ospf-pat-acl.pkt`](lab3-ospf-pat-acl.pkt)
