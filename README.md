# homelab-network
Personal home lab network built with MikroTik, Cisco switching, Debian Server, and Dell OptiPlex. Includes network topology, IP addressing, configurations, experiments, and troubleshooting notes.
# 🏠 HomeLab Network

> A personal networking and systems administration home lab built for hands-on learning, experimentation, and documentation.

## 📌 About This Project

This is my personal HomeLab project where I am learning and practicing:

- Computer networking
- Routing and switching
- MikroTik RouterOS
- Cisco managed switching
- Linux server administration
- Network security
- VLANs
- Network troubleshooting
- Packet analysis
- Infrastructure documentation

The goal is to learn by **building, testing, breaking, troubleshooting, and documenting** a real network environment.

---

## 🎯 Project Goals

- [ ] Understand networking fundamentals
- [ ] Learn IPv4 addressing and subnetting
- [ ] Learn DHCP and DNS
- [ ] Learn routing and NAT
- [ ] Learn MikroTik RouterOS
- [ ] Learn Cisco switching
- [ ] Understand VLANs
- [ ] Configure trunk and access ports
- [ ] Learn inter-VLAN routing
- [ ] Configure firewall rules
- [ ] Learn network troubleshooting
- [ ] Analyze traffic with Wireshark
- [ ] Learn Linux server administration
- [ ] Deploy network services
- [ ] Learn network monitoring
- [ ] Build a secure and documented home network

---

# 🖥️ Hardware

| Device | Model | Role | Status |
|---|---|---|---|
| ISP Router/ONT | Huawei | Internet Gateway | 🟢 Active |
| Router | MikroTik RB951Ui-2HnD | Main Router | 🟢 Active |
| Managed Switch | Cisco SF350-24 | Network Switch | 🟢 Active |
| Workstation | Dell OptiPlex | Lab Workstation | 🟢 Active |
| Server | Debian Server | Linux Server | 🟢 Active |
| Access Point | IgniteNet SP-W2-AC1200 | Wi-Fi / Wireless Lab | 🟡 Planned |
| Lab Router | TP-Link TL-WR841N | Networking Experiments | 🟡 Planned |
| Lab Router | Raisecom | Testing / Experiments | 🟡 Planned |

---

# 🌐 Current Network

```text
                         INTERNET
                             │
                             │
                    ┌─────────────────┐
                    │  Huawei Router  │
                    │   / ISP Gateway │
                    └────────┬────────┘
                             │
                             │
                    ┌────────▼────────┐
                    │    MikroTik     │
                    │  RB951Ui-2HnD   │
                    │     Router      │
                    └────────┬────────┘
                             │
                             │
                    ┌────────▼────────┐
                    │   Cisco SF350   │
                    │  Managed Switch │
                    └──────┬─────┬────┘
                           │     │
                  ┌────────┘     └─────────┐
                  │                        │
           ┌──────▼──────┐          ┌──────▼──────┐
           │ Dell OptiPlex│          │    Debian   │
           │ Lab Workstation│        │    Server   │
           └──────────────┘          └─────────────┘

🧩 Planned Network Architecture

The long-term goal is to separate different types of devices into logical networks.

VLAN	Purpose	Status
10	Management	⬜ Planned
20	Home / Trusted Devices	⬜ Planned
30	Lab / Testing	⬜ Planned
40	Guest Network	⬜ Planned
50	IoT	⬜ Planned
60	Servers	⬜ Planned

These VLANs will be implemented after the basic network is understood and documented.

🧪 Labs

Practical experiments will be documented here as the project develops.

Lab	Topic	Status
001	Cisco SF350 Firmware Upgrade	🔄 In Progress
002	Basic LAN Configuration	⬜ Planned
003	IP Addressing & Subnetting	⬜ Planned
004	DHCP & DNS	⬜ Planned
005	Cisco VLANs	⬜ Planned
006	MikroTik VLAN Configuration	⬜ Planned
007	Inter-VLAN Routing	⬜ Planned
008	Firewall Configuration	⬜ Planned
009	Wireshark Packet Analysis	⬜ Planned
010	Network Monitoring	⬜ Planned
011	VPN	⬜ Planned


📚 Learning Topics
Networking Fundamentals
OSI Model
TCP/IP Model
Ethernet
MAC Addresses
ARP
IPv4
IPv6
Subnetting
DHCP
DNS
Switching
MAC Address Tables
VLANs
Access Ports
Trunk Ports
802.1Q
STP
Port Security
Routing
Default Gateway
Static Routes
Dynamic Routing
NAT
Inter-VLAN Routing
Security
Firewall Rules
Network Segmentation
Access Control
VPN
Secure Management
Network Monitoring
Linux
Debian Administration
SSH
Networking
Services
Docker
System Monitoring
🛠️ Tools

The following tools may be used during the project:

MikroTik WinBox
Cisco Web GUI
SSH
PuTTY
Wireshark
Linux CLI
GitHub
VS Code
Network diagnostic tools

📖 Documentation
Documentation will include:

docs/
├── hardware/
├── topology/
├── addressing/
├── configurations/
├── troubleshooting/
└── learning-notes/

Configuration files and sensitive information will be handled carefully.

## 🔐 Security
No passwords, private keys, Wi-Fi credentials, API tokens,
or other sensitive information will be stored in this repository.
