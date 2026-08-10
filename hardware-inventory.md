# Hardware Inventory

This document contains the hardware currently used or planned for the HomeLab.

## Active Infrastructure

| Device | Model | Role | Status |
|---|---|---|---|
| ISP Gateway | Huawei | Internet Gateway | 🟢 Active |
| Router | MikroTik RB951Ui-2HnD | Main Router | 🟢 Active |
| Managed Switch | Cisco SF350-24 | Core Switch | 🟢 Active |
| Workstation | Dell OptiPlex | Lab Workstation | 🟢 Active |
| Server | Debian Server | Linux Server | 🟢 Active |

## Additional Lab Hardware

| Device | Model | Intended Role | Status |
|---|---|---|---|
| Wireless AP | IgniteNet SP-W2-AC1200 | Wireless Lab | 🟡 Planned |
| Router | TP-Link TL-WR841N | Router Lab | 🟡 Planned |
| Router | Raisecom | Network Testing | 🟡 Planned |

---

# Device Details

## 1. Huawei ISP Gateway

**Manufacturer:** Huawei  
**Model:** TBD  
**Role:** Internet gateway / ISP equipment  
**ISP:** DishHome

### Responsibilities

- Fiber/ISP connectivity
- Internet access
- Upstream gateway for the HomeLab

### Notes

> Model and configuration details to be documented.

---

## 2. MikroTik RB951Ui-2HnD

**Manufacturer:** MikroTik  
**Model:** RB951Ui-2HnD  
**Role:** Main router

### Responsibilities

- Routing
- NAT
- DHCP
- Firewall
- DNS
- VLAN routing — planned

### Hardware

- 5 × Ethernet ports
- 2.4 GHz wireless
- USB
- RouterOS

### Notes

> Router configuration will be documented after the initial network baseline is established.

---

## 3. Cisco SF350-24

**Manufacturer:** Cisco  
**Model:** SF350-24  
**Role:** Managed switch

### Responsibilities

- Layer 2 switching
- VLANs
- Trunking
- Management
- Network segmentation

### Notes

The switch firmware is currently being reviewed before the HomeLab configuration begins.

---

## 4. Dell OptiPlex

**Manufacturer:** Dell  
**Model:** OptiPlex 7010  
**Role:** Lab workstation

### Responsibilities

- Network administration
- Device configuration
- Testing
- Troubleshooting
- Wireshark
- Management tools

---

## 5. Debian Server

**Operating System:** Debian Linux  
**Role:** HomeLab server

### Planned Responsibilities

- Linux administration practice
- SSH
- Network services
- Docker
- Monitoring
- Other self-hosted services

---

## 6. IgniteNet SP-W2-AC1200

**Manufacturer:** IgniteNet  
**Model:** SP-W2-AC1200  
**Role:** Wireless access point / wireless lab

### Planned Uses

- Wi-Fi
- Multiple SSIDs
- VLAN-aware wireless networking
- Wireless experimentation

---

## 7. TP-Link TL-WR841N

**Manufacturer:** TP-Link  
**Model:** TL-WR841N  
**Role:** Experimental router

### Planned Uses

- Routing experiments
- DHCP
- NAT
- Firewall testing
- Alternative firmware experiments where supported

---

## 8. Raisecom Router

**Manufacturer:** Raisecom  
**Model:** TBD  
**Role:** Experimental/test router

### Planned Uses

- Routing experiments
- Network troubleshooting
- Configuration testing

---

# Hardware Information To Collect

The following information will be added as the HomeLab is documented:

- Exact model
- Hardware revision
- Serial number — **do not publish publicly**
- Firmware version
- RAM / storage where applicable
- Ethernet port count
- Wireless specifications
- Power requirements
- Physical location
- Current role

---

# Security Note

Sensitive information such as:

- Passwords
- Wi-Fi credentials
- Private keys
- ISP credentials
- Serial numbers
- Public IP addresses
- VPN secrets

must not be published in this repository.
