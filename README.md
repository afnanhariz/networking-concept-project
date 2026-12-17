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

## 🖼️ Topologies & Physical Rack Design

1. ![Cisco Logical Topology](images/cisco-logical-topology.png)
   - Enterprise logical network topology showing core/distribution switching, routing, VLAN segmentation, and departmental zones for WealthWise Investment Company.

2. ![GNS3 Logical Topology](images/gns3-logical-topology.png)
   - Simulated logical topology in GNS3 mapping routing and inter-zone connectivity alongside practical implementation notes.

3. ![Physical Floor Layout](images/physical-floor-layout.png)
   - Facility floor plan illustrating the Main Wiring Closet, Server Room, DMZ Server Room, and departmental areas across the office layout.

4. ![Main Wiring Closet Rack](images/main-wiring-closet-rack.png)
   - Physical rack layout for the Main Wiring Closet showing core switches, routers, firewall/gateway appliances, and structured cabling runs.

5. ![Marketing Department Rack](images/marketing-rack-sample.png)
   - Physical rack and workstation/device layout for the Marketing department, covering local switching, cabling, and end-user/VoIP equipment.

6. ![Administration Rack](images/administration-rack-sample.png)
   - Physical rack and device layout for the Administration department, showing switch placement, port connections, and office endpoints.

7. ![Human Resources Rack](images/hr-rack-sample.png)
   - Physical rack and equipment layout for the Human Resources department, organizing departmental switch ports and connected devices.

8. ![Finance Department Rack](images/finance-rack-sample.png)
   - Physical rack and endpoint layout for the Finance department, mapping local access connections and hardware arrangement.

9. ![ICT Department Rack](images/ict-rack-sample.png)
   - Physical rack and workstation layout for the ICT department, illustrating switch connections and local equipment placement.

10. ![Server Room and DMZ Racks](images/server-and-dmz-racks.png)
    - Physical rack views for the Server Room and DMZ Server Room, highlighting server placement, rack organization, and network segregation.

> **Note:** Sample credentials and raw VM images are excluded from this repository.
