# Small Office Network Infrastructure Lab
A practical network infrastructure project built in Cisco Packet Tracer. The project simulates a small office network environment and demonstrates fundamental network administration, configuration, troubleshooting, and security concepts.

### Project Overview
The goal of this project is to design, configure, and document a small enterprise-style network using Cisco networking devices.

The simulated environment consists of multiple network segments separated by VLANs, with inter-VLAN routing, automatic IP address assignment, and basic access control.

### Network Topology
![Network Topology](topology/network-topology.png)

**Devices:**
- 1x Cisco 1941 Router
- 2x Cisco 2960 Switches
- 4x End Devices (PCs)
- 1x Server

### Network Segmentation
The network is divided into three VLANs:

| VLAN ID | Name | Network | Purpose |
|--------|-------|---------|---------|
| 10 | ADMIN | 192.168.10.0/24 | Administration |
| 20 | STAFF | 192.168.20.0/24 | Employees |
| 30 | GUEST | 192.168.30.0/24 | Guest network |

### Technologies and Concepts
- TCP/IP and IPv4 addressing
- VLAN configuration
- Access and Trunk ports (IEEE 802.1Q)
- Inter-VLAN Routing (Router-on-a-Stick)
- DHCP configuration
- DNS configuration and testing
- Access Control Lists (ACLs)
- Cisco IOS Command Line Interface (CLI)
- Network troubleshooting and connectivity testing

### Project Objectives
- Design a segmented small office network.
- Configure VLANs and switch ports.
- Establish communication between network segments through routing.
- Configure automatic IP address assignment.
- Implement basic network access restrictions.
- Test connectivity and troubleshoot network issues.
- Document network configuration and infrastructure.

### Testing and Troubleshooting
The project includes practical verification using Cisco IOS commands and network diagnostic tools, including:
- show ip interface brief
- show vlan brief
- show interfaces trunk
- show ip route
- ping
- tracert

### Tools
- Cisco Packet Tracer
- Cisco IOS CLI
- Git and GitHub

### Project Status

**In Progress**

The project is being developed step by step. Network configuration, connectivity testing, security rules, and technical documentation will be added as each stage is completed.

### Limitations
This is an educational network simulation created in Cisco Packet Tracer. It does not represent a production environment or a fully deployed enterprise network.

Personal network infrastructure learning project – 2026.
