<div align="center">

# 🛡️ CampusShield Enterprise

![CampusShield Enterprise](Images/banner.png)

A complete enterprise campus network designed to simulate a real-world corporate infrastructure using Cisco Enterprise technologies. The project demonstrates hierarchical campus design, dynamic routing, secure site-to-site connectivity, redundancy, and multiple network security mechanisms.

---

![Cisco](https://img.shields.io/badge/Cisco-IOS-blue?style=for-the-badge&logo=cisco)
![OSPF](https://img.shields.io/badge/Routing-OSPF-success?style=for-the-badge)
![EIGRP](https://img.shields.io/badge/Routing-EIGRP-orange?style=for-the-badge)
![GRE](https://img.shields.io/badge/VPN-GRE-blueviolet?style=for-the-badge)
![IPsec](https://img.shields.io/badge/IPsec-Encrypted-darkgreen?style=for-the-badge)
![HSRP](https://img.shields.io/badge/High_Availability-HSRP-red?style=for-the-badge)
![Rapid PVST](https://img.shields.io/badge/STP-Rapid_PVST-yellow?style=for-the-badge)

</div>

---

# 🚀 Project Highlights

- Cisco Three-Tier Campus Design
- Headquarters & Branch Enterprise Infrastructure
- GRE over IPsec Site-to-Site VPN
- OSPF Area 0
- EIGRP over GRE Tunnel
- OSPF ↔ EIGRP Route Redistribution
- HSRP Gateway Redundancy
- LACP & PAgP EtherChannel
- Rapid PVST
- VLAN Segmentation
- Port Security
- DHCP Snooping
- Dynamic ARP Inspection (DAI)
- BPDU Guard
- Root Guard
- Enterprise WAN Connectivity
- Network High Availability

---

# 📑 Table of Contents

- Overview
- Project Objectives
- Network Architecture
- Headquarters Design
- Branch Design
- Network Topology
- Technologies Used
- VLAN Design
- Layer 2 Architecture
- Layer 3 Architecture
- Routing Protocols
- GRE over IPsec VPN
- High Availability
- Layer 2 Security
- Future Improvements
- Learning Outcomes

---

# 📖 Overview

CampusShield Enterprise is a complete enterprise networking project developed to simulate the infrastructure of a modern organization consisting of a Headquarters (HQ) and a Remote Branch.

The project follows Cisco's Hierarchical Campus Design Model to achieve scalability, redundancy, and simplified management. Each site contains Core, Distribution, and Access layers with redundant connections to eliminate single points of failure.

To provide secure communication between both sites, a GRE Tunnel protected with IPsec Transport Mode has been implemented. Dynamic routing protocols operate across the encrypted tunnel, allowing seamless route exchange while maintaining confidentiality and integrity of transmitted traffic.

In addition to routing and WAN technologies, several Layer 2 security mechanisms have been implemented to protect the network against common attacks such as Rogue DHCP Servers, ARP Spoofing, MAC Flooding, and unauthorized switching devices.

The project combines networking fundamentals with enterprise-grade security practices, creating a realistic infrastructure suitable for cybersecurity, network engineering, and infrastructure management demonstrations.

---

# 🎯 Project Objectives

The primary objectives of this project are:

- Design a scalable enterprise campus network.
- Implement Cisco Hierarchical Network Architecture.
- Build redundant Layer 2 and Layer 3 connectivity.
- Secure communication between Headquarters and Branch.
- Implement dynamic routing protocols.
- Provide gateway redundancy.
- Protect the access layer against common attacks.
- Simulate enterprise WAN connectivity.
- Demonstrate best practices for enterprise campus deployments.

---

# 🏢 Network Architecture

The enterprise consists of two geographically separated locations.

## Headquarters (HQ)

The Headquarters contains the primary infrastructure of the organization.

### Components

- Enterprise Router
- Two Core Switches
- Four Distribution Switches
- Six Access Switches
- DHCP Server
- File Server

The HQ acts as the central data center where enterprise services are hosted.

---

## Branch Office

The Branch office represents a remote location connected securely to the Headquarters.

### Components

- Enterprise Router
- Two Core Switches
- Two Distribution Switches
- Three Access Switches
- DHCP Server
- File Server

The Branch maintains independent routing while securely exchanging routes with the HQ over the VPN tunnel.

---

# 🌐 Network Topology

The following topology illustrates the complete enterprise infrastructure.

![Network Topology](Images/network-topology.png)

The topology demonstrates:

- Hierarchical Campus Design
- Dual Core Architecture
- Distribution Layer Redundancy
- EtherChannel Links
- OSPF Area 0
- GRE over IPsec VPN
- EIGRP over Tunnel
- High Availability
- Layer 2 Security

---

# 🛠 Technologies Used

## Layer 2 Technologies

- VLANs
- VTP Version 3
- Rapid PVST
- EtherChannel (LACP)
- EtherChannel (PAgP)
- Dynamic Trunking Protocol (DTP)
- PortFast
- BPDU Guard
- Root Guard
- Port Security
- DHCP Snooping
- Dynamic ARP Inspection

---

## Layer 3 Technologies

- Inter-VLAN Routing
- OSPF Area 0
- EIGRP
- Route Redistribution
- Static Default Routing

---

## WAN Technologies

- GRE Tunnel
- IPsec VPN
- GRE over IPsec
- NAT/PAT

# 🗂 VLAN Design

The enterprise network is segmented into multiple VLANs to improve security, reduce broadcast domains, and simplify network management.

| VLAN |
| ---- |
| 10   |
| 20   |
| 30   |
| 40   |
| 50   |
| 60   |
| 70   |
| 80   |

> VLAN segmentation provides logical isolation between departments while maintaining centralized routing through the Distribution Layer.

---

# 🖧 Layer 2 Architecture

The switching infrastructure follows Cisco's three-tier hierarchical design to improve scalability and simplify troubleshooting.

The Access Layer connects end devices and enforces security policies.

The Distribution Layer aggregates access switches, performs inter-VLAN routing, and provides gateway redundancy.

The Core Layer delivers high-speed Layer 3 forwarding between distribution switches and WAN connectivity.

---

## VLAN Trunking

802.1Q trunking is implemented between switching layers to transport VLAN traffic efficiently.

Features implemented include:

- IEEE 802.1Q
- Dynamic Trunking Protocol (DTP)
- Native VLAN Configuration
- Allowed VLAN Lists

---

## EtherChannel

To increase bandwidth and eliminate single-link failures, multiple physical interfaces are bundled using EtherChannel.

The project demonstrates both Cisco-supported negotiation protocols.

### LACP

Used on selected links for standards-based aggregation.

Features:

- IEEE 802.3ad Standard
- Automatic Negotiation
- Link Redundancy
- Load Balancing

### PAgP

Implemented on additional uplinks to demonstrate Cisco proprietary link aggregation.

Features:

- Cisco Proprietary
- Automatic Bundle Formation
- Increased Throughput
- Fault Tolerance

---

## Rapid PVST

Rapid Per-VLAN Spanning Tree (Rapid PVST) is deployed to eliminate Layer 2 loops while providing significantly faster convergence compared to traditional STP.

Benefits include:

- Fast Topology Convergence
- Loop Prevention
- Per-VLAN Spanning Tree Instances
- Improved Network Stability

---

# ⚡ High Availability

Enterprise networks must remain operational even during device or link failures.

To achieve this, the project implements multiple redundancy mechanisms.

## HSRP

Hot Standby Router Protocol (HSRP) provides gateway redundancy for end devices.

Advantages:

- Virtual Default Gateway
- Automatic Failover
- Transparent Recovery
- Increased Network Availability

---

## Redundant Core Design

The Headquarters contains two Core Switches operating as redundant Layer 3 devices.

This architecture minimizes downtime by providing multiple forwarding paths between distribution switches.

---

## Redundant Distribution Layer

Multiple Distribution Switches aggregate the Access Layer and maintain resilient connectivity toward the Core Layer.

This design eliminates single points of failure while improving scalability.

---

# 🌍 Dynamic Routing

Dynamic routing allows routers to exchange reachability information automatically without requiring manual route configuration.

The enterprise uses multiple routing protocols based on the role of each network segment.

---

## OSPF

Open Shortest Path First (OSPF) operates inside both Headquarters and Branch campus networks.

### Features

- Link-State Routing Protocol
- Fast Convergence
- Hierarchical Design
- Cost-Based Path Selection
- Scalable Enterprise Routing

OSPF is responsible for exchanging routes between Core, Distribution, and internal routers within each site.

---

## EIGRP

Enhanced Interior Gateway Routing Protocol (EIGRP) is configured exclusively across the GRE Tunnel.

Running EIGRP over the encrypted tunnel allows dynamic route exchange between geographically separated sites while preserving multicast functionality.

### Features

- Fast Convergence
- Unequal Cost Load Balancing
- Low Bandwidth Consumption
- Reliable Neighbor Relationships

---

## Route Redistribution

Since different routing protocols operate within different parts of the enterprise, mutual redistribution is configured on the WAN routers.

Redistribution enables seamless communication between:

- OSPF Networks
- EIGRP Tunnel Networks

This ensures complete end-to-end connectivity across the enterprise.

---

# 🔐 GRE over IPsec VPN

Secure communication between Headquarters and Branch is achieved using GRE encapsulated inside an IPsec VPN.

```
Branch LAN
      │
      ▼
   GRE Tunnel
      │
      ▼
IPsec Transport Mode
      │
      ▼
 Public WAN
      │
      ▼
 Headquarters
```

### Why GRE?

GRE allows the transport of multicast and routing protocol traffic, making it ideal for dynamic routing.

### Why IPsec?

IPsec encrypts GRE packets to ensure:

- Confidentiality
- Integrity
- Authentication
- Secure Site-to-Site Communication

The VPN successfully supports dynamic routing while protecting enterprise traffic across the WAN.

---

# 🛡️ Layer 2 Security

Enterprise access networks are vulnerable to several common attacks. To mitigate these risks, multiple Cisco Layer 2 security mechanisms have been implemented throughout the campus infrastructure.

---

## Port Security

Port Security restricts the number of MAC addresses that can be learned on an access interface.

### Configuration

- Sticky MAC Address Learning
- Maximum of One MAC Address per Port
- Violation Protection

### Benefits

- Prevents MAC Flooding attacks
- Blocks unauthorized devices
- Protects the CAM Table
- Improves endpoint security

---

## DHCP Snooping

DHCP Snooping protects the network against Rogue DHCP Servers by allowing DHCP responses only from trusted interfaces.

### Features

- Trusted and Untrusted Ports
- DHCP Binding Database
- DHCP Message Validation
- Rate Limiting

### Benefits

- Prevents Rogue DHCP Servers
- Eliminates Fake Gateway Distribution
- Protects Client Address Assignment

---

## Dynamic ARP Inspection (DAI)

Dynamic ARP Inspection validates ARP packets using the DHCP Snooping Binding Table before forwarding them.

### Features

- ARP Packet Validation
- Trusted Interfaces
- DHCP Binding Verification

### Benefits

- Prevents ARP Spoofing
- Blocks ARP Poisoning
- Protects Default Gateway Integrity

---

## BPDU Guard

BPDU Guard is enabled on all access ports configured with PortFast.

If a switch is accidentally connected to an access interface, the port is immediately placed into the err-disabled state.

### Benefits

- Prevents Unauthorized Switch Connections
- Protects STP Topology
- Secures Edge Ports

---

## Root Guard

Root Guard is configured on Distribution Switch interfaces facing downstream switches.

This ensures that no access switch can become the Root Bridge by sending superior Bridge Protocol Data Units (BPDUs).

### Benefits

- Preserves Root Bridge Stability
- Protects the Spanning Tree Topology
- Prevents Accidental Root Elections

---

# 🔍 Testing & Validation

Each implemented technology was tested to verify correct operation.

## Routing

```bash
show ip route
show ip ospf neighbor
show ip eigrp neighbors
show ip protocols
```

---

## High Availability

```bash
show standby brief
show standby
```

---

## VPN

```bash
show crypto isakmp sa
show crypto ipsec sa
show interface tunnel
```

---

## EtherChannel

```bash
show etherchannel summary
show etherchannel port-channel
```

---

## VLANs

```bash
show vlan brief
show interfaces trunk
```

---

## Spanning Tree

```bash
show spanning-tree
show spanning-tree root
```

---

## DHCP Snooping

```bash
show ip dhcp snooping
show ip dhcp snooping binding
```

---

## Dynamic ARP Inspection

```bash
show ip arp inspection
```

---

## Port Security

```bash
show port-security
show port-security interface
```

---

# 🚀 Future Improvements

The following enhancements can be integrated into future versions of the project:

- SNMP-based Network Monitoring
- Syslog Centralized Logging
- NetFlow Traffic Analysis
- Cisco ISE Integration
- Network Automation with Python
- REST API Integration
- AI-powered Intrusion Detection
- Zero Trust Policy Enforcement
- Real-time Monitoring Dashboard
- Configuration Backup Automation

---

# 🎓 Learning Outcomes

This project provided practical experience with:

- Enterprise Campus Network Design
- Cisco Hierarchical Architecture
- Layer 2 Switching Technologies
- Dynamic Routing Protocols
- Secure Site-to-Site VPN Deployment
- High Availability Mechanisms
- Layer 2 Security Best Practices
- Enterprise Troubleshooting Methodologies
- WAN Connectivity
- Cisco IOS Configuration and Verification

---

# 👨‍💻 Author

**Mohamed Sami**

Network Security Engineer | Defensive Security Solutions

---

# 🙏 Acknowledgments

Special thanks to the instructors, mentors, and technical communities whose educational resources contributed to the successful completion of this project.

---

# ⭐ Support

If you found this project helpful, consider giving it a **Star ⭐** on GitHub.

Your support helps showcase the project and encourages future development.

---

<div align="center">

### Thank you for visiting CampusShield Enterprise

Building secure, scalable, and resilient enterprise networks.

⭐ Don't forget to star the repository if you like the project!

</div>
