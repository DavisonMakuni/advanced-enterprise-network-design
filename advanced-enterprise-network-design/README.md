# Advanced Enterprise Network Design

## Overview
This project demonstrates the design and implementation of a simulated enterprise network using Cisco Packet Tracer. The network was developed as part of an advanced networking project and focuses on scalable infrastructure, VLAN segmentation, inter-VLAN routing, and dynamic routing protocols.

## Technologies & Concepts Used
- Cisco Packet Tracer
- VLAN Configuration
- Trunking
- Inter-VLAN Routing using SVIs
- OSPF Dynamic Routing
- IPv4 Addressing & Subnetting
- Layer 2 & Layer 3 Switching
- Enterprise Network Design
- Routing Verification & Connectivity Testing

## Network Features
- Multiple VLAN segmentation for departments
- Layer 3 switching using SVIs
- OSPF routing between routers
- Trunk links between switches
- End-to-end connectivity verification
- Ping and route testing across networks

## Devices Configured
- Routers: R1, R2
- Distribution Switches: D1, D2, D3
- Access Switches: A1, A2, A3, A4

## Sample VLAN Configuration
```bash
interface Vlan10
 ip address 172.16.0.1 255.255.255.0
 no shutdown
```

## Verification Commands
```bash
show vlan brief
show interfaces trunk
show ip interface brief
show ip route
```

## Skills Demonstrated
- Enterprise network configuration
- Cisco IOS CLI configuration
- Troubleshooting and verification
- Routing and switching concepts
- Network segmentation and security
- Infrastructure documentation

## Author
Davison Makuni
Computer Science Student | Aspiring AI & Software Developer
