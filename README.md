# CSCI 4330: Enterprise Network Design & Simulation (WealthWise Investment Company)

A team academic project for **CSCI 4330 – Networking Concept and Practices** (Semester 1, 2024/2025, Kulliyyah of Information and Communication Technology, IIUM), designing a multi-department enterprise network for **WealthWise Investment Company** across Administration, Finance, Human Resources, Marketing, ICT, Server Room, and DMZ zones.

## Network Architecture & Key Design Elements
* **Departmental & Server Segmentation:** Planned device requirements across departments (PCs, laptops, tablets, smartphones/BYOD, VoIP phones, printers) alongside dedicated **Server Room** and **DMZ Server Room** infrastructure.
* **Redundancy & Dynamic Routing:** Designed dual core/edge paths using **OSPF** dynamic routing and **HSRP** (`standby`) virtual gateways on core switch VLANs (`VLAN 10` Management, `VLAN 20` LAN, `VLAN 30` WLAN, `VLAN 70` VoIP, `VLAN 90` Server, and `VLAN 199` unused/blackhole ports).
* **Switching, VoIP & Security:** Included LACP Port-Channel trunks, `PortFast` / `BPDU Guard`, Cisco IOS router/switch configurations, VoIP telephony (`ePhone` / DHCP pool), and ASA firewall interface security levels/NAT/ACLs.
* **Hardware Evaluation & Bill of Materials:** Compared enterprise hardware options (routers, switches, WAPs, firewalls, VoIP, cabling, servers, workstations, and printers) with an itemized cost breakdown.

## Simulation & Implementation Notes
* **Logical & Physical Topologies:** Modeled logical topologies and physical rack/room layouts, documenting IPv4 addressing tables, VLAN assignments, and device configurations.
* **GNS3 vs. Packet Tracer Reality:** Documented practical challenges encountered when attempting to implement the full topology (including DHCP server and DMZ buffer zone) in GNS3 versus simulated configurations.

## Team & Course Context
* **Course:** CSCI 4330 – Networking Concept and Practices (Semester 1, 2024/2025), IIUM
* **Group Members:** Danish Haikal Bin Mohammad, Aiman Kamil Bin Zainuddin, Muhammad Thaqif Bin Ghulam Hussain, Muhammad Afnan Hariz Bin Abdul Kahar, Nur Faqihah Mastura Binti Ismail, Ahmad Fahmi Bin Mohd Zaki, Wan Hasanul Rifqi Bin Wan Hishamudin
* **Lecturer:** Dr. Zainab Senan Mahmod Attar Bashi

> **Note:** Sample credentials and raw VM images are excluded from this repository.
