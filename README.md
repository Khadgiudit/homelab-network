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
