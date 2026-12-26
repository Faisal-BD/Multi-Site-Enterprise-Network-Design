
# 🌐 Multi-Site Enterprise Network Design

A multi-site enterprise network designed and simulated using **Cisco Packet Tracer**, featuring VLAN segmentation, WAN connectivity, routing, firewall security, and centralized network services.

---

## 📌 Project Overview

This project demonstrates the design and implementation of a multi-site enterprise network connecting two organizational sites through a WAN backbone.

The network is designed to provide secure communication between different departments, efficient resource sharing, centralized network services, and reliable inter-site connectivity.

### 🎯 Project Objectives

- Design a multi-site enterprise network infrastructure.
- Implement VLAN-based departmental segmentation.
- Establish WAN connectivity between two sites.
- Configure routing between different networks.
- Implement firewall-based network security.
- Provide centralized network services.
- Test connectivity and communication between network devices.

---

## 🏗️ Network Architecture

The network consists of two major sites connected through a central WAN/Cloud infrastructure.

### Site 1 – Chattala

**Network Components:**
- Cisco ASA 5506-X Firewall
- Cisco 2911 Routers
- Cisco 2960 Switches
- DNS Server
- Email Server
- FTP/TFTP/Syslog Server
- Wireless LAN Controller
- PCs and Network Printers

### Site 2 – Chattala

**Network Components:**
- Cisco 2911 Routers
- Cisco 2960 Switches
- DNS Server
- FTP/TFTP/Syslog Server
- Wireless LAN Controller
- PCs

### WAN / Cloud Infrastructure

- Four Cisco 2911 Routers
- Serial WAN Connections
- Point-to-Point IP Addressing
- Site-to-Site Tunnel Endpoints

---

## 🔀 VLAN Configuration

Departmental network segmentation is implemented using VLANs.

### Site 1

| VLAN ID | Department | Network |
|---|---|---|
| 40 | HR | 192.168.40.0 |
| 50 | Engineering | 192.168.50.0 |
| 60 | IT | 192.168.60.0 |

### Site 2

| VLAN ID | Department | Network |
|---|---|---|
| 70 | Field | 192.168.70.0 |
| 80 | BP | 192.168.80.0 |
| 90 | Engineering | 192.168.90.0 |

**Benefits of VLAN Segmentation:**
- Improved network organization.
- Reduced broadcast domains.
- Better departmental separation.
- Easier network administration.
- Support for access-control policies.

---

## 🌍 WAN IP Addressing

The WAN infrastructure uses `/30` subnets for point-to-point router connections.

| Network | Subnet Mask | Purpose |
|---|---|---|
| 192.168.2.0/30 | 255.255.255.252 | Serial WAN Link |
| 192.168.3.0/30 | 255.255.255.252 | Serial WAN Link |
| 192.168.5.0/30 | 255.255.255.252 | Serial WAN Link |
| 192.168.6.0/30 | 255.255.255.252 | Site 1 WAN Link |
| 192.168.7.0/30 | 255.255.255.252 | Site 2 WAN Link |

---

## 🖥️ Network Services

The topology includes several enterprise network services.

| Service | Description |
|---|---|
| DHCP | Automatic IP address assignment |
| DNS | Domain name resolution |
| Email | Network-based email communication |
| FTP | File transfer |
| TFTP | Trivial File Transfer Protocol |
| Syslog | Centralized network logging |
| Wireless LAN Controller | Centralized wireless network management |

---

## 🔐 Network Security

A Cisco ASA 5506-X Firewall is included at Site 1 to provide a security boundary.

The firewall can be used to:
- Control incoming and outgoing traffic.
- Apply access-control policies.
- Restrict unauthorized communication.
- Improve network security.

Actual firewall policies and rules should be verified from the device configuration.

---

## 🔗 Site-to-Site Connectivity

The WAN architecture includes two routers labelled:

- `tunnel_start`
- `tunnel_end`

These devices indicate a potential tunnel-based connection between the two sites.

The exact tunnel technology and routing configuration should be verified from the router configurations.

---

## 🧪 Testing and Verification

The following tests can be performed to verify network functionality:

- [ ] Verify IP addressing and subnet masks.
- [ ] Test connectivity between devices in the same VLAN.
- [ ] Verify VLAN assignments.
- [ ] Test inter-VLAN communication.
- [ ] Verify WAN connectivity.
- [ ] Test communication between both sites.
- [ ] Verify DHCP address assignment.
- [ ] Test DNS resolution.
- [ ] Test FTP and email services.
- [ ] Verify firewall access-control policies.

---

## 🛠️ Technologies & Tools

| Technology | Purpose |
|---|---|
| Cisco Packet Tracer | Network design and simulation |
| Cisco 2911 | Routing |
| Cisco 2960 | Switching |
| Cisco ASA 5506-X | Firewall security |
| VLAN | Network segmentation |
| IPv4 Subnetting | IP address management |
| WAN | Inter-site connectivity |
| DNS / DHCP | Network services |

---

## 📂 Project Structure

```text
Multi-Site-Enterprise-Network-Design/
│
├── Multi-Site-Enterprise-Network-Design.pkt
│
├── README.md
│
└── screenshots/
    ├── topology.png
    ├── site-1.png
    ├── site-2.png
    └── network-testing.png
```

---

## 🚀 How to Run the Project

1. Install **Cisco Packet Tracer**.
2. Clone or download this repository.
3. Open the `.pkt` project file using Cisco Packet Tracer.
4. Explore the network topology.
5. Inspect router, switch, and firewall configurations.
6. Run connectivity tests using the simulation.

---

## 📚 Learning Outcomes

Through this project, the following networking concepts can be explored:

- Enterprise network architecture.
- VLAN configuration and management.
- Router and switch configuration.
- IP addressing and subnetting.
- WAN connectivity.
- Network services and infrastructure.
- Firewall security concepts.
- Network troubleshooting.

---

## 👨‍💻 Author

**Aminur Refat Faisal**
CSE, American Internation University-Bangladesh

---

## ⭐ Acknowledgement

This project was developed as part of an academic Computer Networks project using Cisco Packet Tracer.

If you find this project useful, feel free to explore the repository and share your feedback.

---

**Made with Cisco Packet Tracer ❤️**
