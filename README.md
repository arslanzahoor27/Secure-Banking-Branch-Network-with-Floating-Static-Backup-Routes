# Secure Banking Branch Network with Floating Static Backup Routes.

A multi-branch banking network simulation built in **Cisco Packet Tracer** connecting a central Head Office (Lahore) with two regional branches (Mandi Bahauddin and Gujrat) using redundant serial WAN links, VLAN segmentation, and Access Control Lists.

## Network Topology

<img width="1600" height="633" alt="image" src="https://github.com/user-attachments/assets/5aab66c0-c10f-43bf-9430-33255f39757e" />


* **Architecture:** Hub-and-spoke topology centered at `R-Lahore`
* **WAN Links:** 4 serial point-to-point links (1 Primary + 1 Backup per branch)
* **Branches:** Lahore (Head Office + Bank Server), Mandi Bahauddin, Gujrat

## Key Features

* **Redundant Routing:** Static routing (`AD 1`) for primary paths and Floating Static Backup Routes (`AD 10`) for automatic failover when a primary link goes down.
* **VLAN Segmentation & Trunking:** `VLAN 10` (Users) and `VLAN 20` (Bank Server) separated on `SW-LAHORE` with IEEE 802.1Q trunking (`Fa0/1`) and Router-on-a-Stick (`Gi0/0.10`, `Gi0/0.20`).
* **Security (Extended ACL 110):** Restricts access to the central Bank Server (`192.168.20.10`) to authorized HTTP (`80`), HTTPS (`443`), and ICMP traffic.
* **Centralized Web Portal:** Verified HTTP access to the banking portal at `http://192.168.20.10`.

## IP Addressing Summary

| Location / Link | Network / Subnet | Gateway / Interface | Next-Hop / Host |
| :--- | :--- | :--- | :--- |
| Lahore Users (VLAN 10) | `192.168.10.0/24` | `192.168.10.1` (`Gi0/0.10`) | `192.168.10.2` (PC1) |
| Lahore Server (VLAN 20) | `192.168.20.0/24` | `192.168.20.1` (`Gi0/0.20`) | `192.168.20.10` (Bank Server) |
| Mandi Branch LAN | `192.168.2.0/24` | Via `R-Mandi` | `10.0.0.2` (AD 1) / `10.0.0.6` (AD 10) |
| Gujrat Branch LAN | `192.168.3.0/24` | Via `R-Gujrat` | `10.0.0.10` (AD 1) / `10.0.0.14` (AD 10) |

## Contributors

* **Muhammad Arslan** (`@arslanzahoor27`) - 25031504-052
* **Hadia Azhar** (`@hadiaazhar30-art`) - 25031504-067
* **Khudeejah Noor** (`@khadeejanoor99-design`) - 25031504-090

**Department of Artificial Intelligence | University of Rasul**
Course: Computer Networks (Lab) | Instructor: Mr. Abdur Rehman Riaz
