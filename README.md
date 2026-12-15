# Small Office Network Infrastructure Lab
A practical network infrastructure project built in Cisco Packet Tracer. The project simulates a small office network environment and demonstrates fundamental network administration, configuration, troubleshooting, and security concepts.

### Project Overview
The goal of this project is to design, configure, and document a small enterprise-style network using Cisco networking devices.

The simulated environment consists of multiple network segments separated by VLANs, with inter-VLAN routing, automatic IP address assignment, and basic access control.

### Network Topology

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
