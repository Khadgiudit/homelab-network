# HomeLab Network Topology

## Physical Topology

The current HomeLab uses a Huawei ISP gateway, MikroTik router,
Cisco managed switch, Dell OptiPlex workstation, and Debian server.

```text
                    INTERNET
                       │
                       │
                Huawei LAN 1
                       │
                       ▼
               MikroTik ether1
                 RB951Ui-2HnD
                       │
                       │ ether2
                       │
                       │  TRUNK
                       ▼
                 Cisco SF350-24
                    │       │
                 Port 2   Port 3
                    │       │
                    ▼       ▼
                  Dell    Debian
               OptiPlex   Server
Physical Connections
From	Port	To	Port	Purpose
Huawei	LAN 1	MikroTik	ether1	WAN / Internet
MikroTik	ether2	Cisco SF350	Port 1	VLAN trunk
Cisco SF350	Port 2	Dell OptiPlex	Ethernet	Workstation
Cisco SF350	Port 3	Debian Server	Ethernet	Server
Device Roles
Huawei Router / ONT

Provides connectivity to the ISP and Internet.

MikroTik RB951Ui-2HnD

Main router responsible for routing, NAT, DHCP, firewalling,
and eventually inter-VLAN routing.

Cisco SF350-24

Managed switch responsible for Layer 2 connectivity,
VLANs, trunking, and network segmentation.

Dell OptiPlex

Primary HomeLab workstation used for management, testing,
and network troubleshooting.

Debian Server

Linux server used for server administration practice,
network services, and future HomeLab projects.

Planned VLAN Architecture
VLAN	Purpose	Status
10	Management	Planned
20	Home / Trusted	Planned
30	Lab	Planned
40	Guest	Planned
50	IoT	Planned
60	Servers	Planned
Notes

The MikroTik-to-Cisco connection is planned as an 802.1Q VLAN trunk.

VLAN configuration will be implemented after the basic network
connectivity and device management access have been verified.
