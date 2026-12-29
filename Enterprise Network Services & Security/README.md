# Enterprise Network Services & Security

## Overview

This lab demonstrates the implementation of essential enterprise network services and security policies using Cisco Packet Tracer.

The network represents a small company with separate HR, IT, and Server departments, connected through a centralized router and switch.

## Network Topology

- 1 Cisco 2911 HQ Router
- 1 Cisco 2911 ISP Router
- 1 Cisco 2960 Switch
- 4 PCs
- 1 Server providing DHCP and DNS services

## Network Design

Department| VLAN| Network
HR| 10| 192.168.10.0/24

IT| 20| 192.168.20.0/24

Servers| 30| 192.168.30.0/24


- Server IP: "192.168.30.10"
- WAN Network: "203.0.113.0/30"
- ISP Loopback: "8.8.8.8/32"

## Configuration & Implementation

1. VLANs & Inter-VLAN Routing

- Created VLAN 10, VLAN 20, and VLAN 30.
- Configured Access and Trunk ports.
- Implemented Router-on-a-Stick for inter-VLAN communication.

2. DHCP & DNS

- Configured centralized DHCP services for all VLANs.
- Used DHCP Relay ("ip helper-address") to forward client requests.
- Configured DNS service with a local domain record.

3. NAT Overload (PAT)

- Configured NAT Overload to allow multiple internal devices to share one external IP address.
- Verified translations using NAT commands.

4. Access Control Lists (ACL)

- Configured an Extended ACL to block traffic from HR to IT.
- Allowed other required network communication.

5. ISP Connectivity

- Configured a default route toward the ISP.
- Used an ISP loopback interface to simulate an external destination.

## Verification Commands

show vlan brief  
show interfaces trunk
show ip interface brief
show ip route
show ip nat translations
show ip nat statistics
show access-lists

## Key Concepts Practiced

- VLAN Segmentation
- Router-on-a-Stick
- DHCP and DHCP Relay
- DNS Configuration
- NAT Overload (PAT)
- Extended ACL
- Default Routing
- Network Connectivity Testing

## Tools

Cisco Packet Tracer
