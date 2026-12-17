# CSCI 4330 – Networking Concept and Practices: WealthWise Investment Company

**Institution:** Kulliyyah of Information and Communication Technology (KICT), International Islamic University Malaysia (IIUM)  
**Course:** CSCI 4330 – Networking Concept and Practices (Semester 1, 2024/2025)  
**Section:** 1 (Group Project)  
**Author / Portfolio Owner:** Muhammad Afnan Hariz Bin Abdul Kahar *(Lead Contributor: Physical Rack & Room Layout Design)*  
**Lecturer:** Dr. Zainab Senan Mahmod Attar Bashi  

---

## 1.0 Introduction
WealthWise Investment Company is a financial services firm requiring a reliable, segmented, and high-availability enterprise network to support client portfolio management, internal communications, and daily operations. This project documents the end-to-end design of a multi-department enterprise network across **Administration**, **Finance**, **Human Resources**, **Marketing**, **ICT**, a **Server Room**, and a **DMZ Server Room**.

## 2.0 Network Requirements & Department Breakdown
| Department / Zone | Desktop PCs | VoIP Phones | Printers | BYOD (Laptops / Smartphones) | Servers | Total |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Administration** | 1 | 2 | 1 | 5 Laptops, 5 Smartphones | — | 14 |
| **Finance** | 1 | 2 | 1 | 5 Laptops, 5 Smartphones | — | 14 |
| **Human Resources** | 1 | 2 | 1 | 10 Laptops, 15 Smartphones | — | 29 |
| **Marketing** | 1 | 2 | 1 | 5 Laptops, 5 Smartphones | — | 14 |
| **Server Room** | — | — | — | — | 3 (DHCP, DNS, RADIUS) | 3 |
| **DMZ Server Room** | — | — | — | — | 5 (FTP, Web, Email, App, NAS) | 5 |

## 3.0 Hardware Selection & Financial Cost Summary
Enterprise hardware options were compared across routers, switches, wireless access points, firewalls, VoIP, cabling, cloud storage, workstations, printers, and servers. The finalized Bill of Materials totaled **RM 120,382.12**, featuring:
- **Routers:** TP-Link Archer AX1800 (2 units)
- **Switches:** TP-Link TL-SG108 (9 units)
- **Wireless Access Points:** Ubiquiti UniFi UAP-AC-PRO (5 units)
- **Firewalls:** Fortinet FortiGate 100F (2 units)
- **VoIP:** RingCentral (10 seats)
- **Servers & Workstations:** HPE ProLiant ML350 Gen10 (8 units), Lenovo ThinkStation P3 (8 units)

## 4.0 Network Design

### 4.1 Logical Design
- **High Availability & Routing:** Implemented **OSPF (Area 0, Process ID 35)** across edge routers (`R1`, `R2`, `R3`), firewalls (`FW-1`, `FW-2`), and core switches (`CORE-SW1`, `CORE-SW2`), paired with **HSRP (`standby`)** virtual gateways on core switch SVIs for redundancy.
- **VLAN Segmentation:**
  - `VLAN 10` — MANAGEMENT (`192.168.10.0/24`)
  - `VLAN 20` — LAN (`172.16.0.0/16`)
  - `VLAN 30` — WLAN (`10.20.0.0/16`)
  - `VLAN 70` — VOIP (`172.30.0.0/16`)
  - `VLAN 90` — SERVER (`10.11.11.32/27`)
  - `VLAN 199` — BLACKHOLE (unused switch ports shut down)

### 4.2 Physical Rack & Room Layout Design *(My Specific Contribution)*
Designed and structured the **physical topology and rack wiring layouts** in Cisco Packet Tracer across all corporate zones:
- **Main Wiring Closet:** Organized Power Distribution Devices, redundant firewalls (`FW-1`, `FW-2`), Voice Gateway, WLAN Controller, edge routers (`R1`, `R2`, `R3`), ISP switch (`S1`), and dual core switches (`CORE-SW1`, `CORE-SW2`), plus external internet user PCs.
- **Departmental Racks & Tables:** Laid out standardized switch/LAP racks and tabletop cabling for **Administration**, **Marketing**, **Human Resources**, **Finance**, and **ICT** departments (connecting department switches, lightweight APs, VoIP phones, desktop PCs, printers, and BYOD wireless devices).
- **Server Room & DMZ Racks:** Structured dedicated rack enclosures housing `SER-SW` (`DHCP-SERVER`, `RADIUS-SERVER`, `DNS-SERVER`) and `DMZ-SW` (`APP-SERVER`, `FTP-SERVER`, `WEB-SERVER`, `EMAIL-SERVER`, `NAS-STORAGE`).

## 5.0 Device Configuration Highlights
- **Edge Routers (`R1`, `R2`, `R3`):** Configured point-to-point `/30` links and OSPF Process 35 (`Area 0`).
- **Core Switches (`CORE-SW1`, `CORE-SW2`):** Configured LACP EtherChannel (`Port-channel1`), 802.1Q trunking, SVIs with `ip helper-address 10.11.11.38`, and HSRP virtual gateways.
- **Access Switches (`MK-SW`, `HR-SW`, `FIN-SW`, `ADM-SW`, `ICT-SW`, `SER-SW`, `DMZ-SW`):** Assigned access/voice VLANs, enabled `spanning-tree portfast` and `bpduguard`, shut down unused ports in `VLAN 199`, and restricted VTY access via SSHv2 and ACL 1.
- **Voice Gateway (`VoIP-RT`):** Configured `VOIP-POOL` DHCP (`option 150`), `telephony-service`, and `ephone` extensions (`401–410`).
- **Firewalls (`FW-1`, `FW-2`):** Configured `OUTSIDE1`, `OUTSIDE2`, `DMZ`, `INSIDE1`, and `INSIDE2` security zones, dynamic NAT, and inspection policies.

## 6.0 Simulation Notes & Limitations
- While the full topology (including DHCP server and DMZ buffer zone) was designed and documented in Cisco Packet Tracer, implementing the complete DMZ and DHCP server workflow in **GNS3** encountered simulation constraints that were documented alongside the logical and physical designs.

## 7.0 Team & Course Context
- **Course:** CSCI 4330 – Networking Concept and Practices (Semester 1, 2024/2025), IIUM
- **Group Members:** Danish Haikal Bin Mohammad, Aiman Kamil Bin Zainuddin, Muhammad Thaqif Bin Ghulam Hussain, Muhammad Afnan Hariz Bin Abdul Kahar, Nur Faqihah Mastura Binti Ismail, Ahmad Fahmi Bin Mohd Zaki, Wan Hasanul Rifqi Bin Wan Hishamudin
- **Lecturer:** Dr. Zainab Senan Mahmod Attar Bashi

> **Security Note:** All lab passwords and Cisco Type-7 hashes have been sanitized from the public configuration templates in `configs/`.