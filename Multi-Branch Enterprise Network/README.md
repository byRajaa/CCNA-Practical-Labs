# Multi-Branch Enterprise Network

## Project Overview

Designed and configured a multi-branch enterprise network for a company operating across three locations in Syria: Damascus, Homs, and Aleppo.

The network follows a Hub-and-Spoke topology, with Damascus serving as the headquarters. Both Homs and Aleppo connect directly to Damascus, with no direct physical connection between the two branches.

## Network Topology

- Damascus (HQ): Main office and central server.
- Homs: Branch office connected to Damascus.
- Aleppo: Branch office connected to Damascus.

## Devices Used

- 3 Cisco 2911 Routers
- 3 Cisco 2960 Switches
- 6 PCs
- 1 Server

## Technologies Implemented

- VLANs and Trunking
- Router-on-a-Stick
- Inter-VLAN Routing
- DHCP Configuration
- OSPF Dynamic Routing
- Extended Access Control Lists (ACLs)
- SSH Remote Management
- DNS Service

## IP Addressing & VLAN Segmentation

Damascus (HQ):

- VLAN 10 – Staff: "192.168.10.0/24"
- VLAN 20 – Servers: "192.168.20.0/24"
- VLAN 30 – Guest: "192.168.30.0/24"

Homs Branch:

- VLAN 60 – Staff: "192.168.60.0/24"
- VLAN 70 – Guest: "192.168.70.0/24"

Aleppo Branch:

- VLAN 40 – Staff: "192.168.40.0/24"
- VLAN 50 – Guest: "192.168.50.0/24"

## Network Services & Security

- DHCP provides automatic IP address allocation for staff and guest networks at each branch.
- A central server in Damascus provides DNS services.
- OSPF enables dynamic routing between all three locations.
- ACLs restrict guest networks from accessing internal company networks.
- SSH provides secure remote management of network devices.

## Routing Design

- Damascus acts as the central hub.
- Homs and Aleppo connect directly to Damascus through separate WAN links.
- Communication between Homs and Aleppo is routed through Damascus using OSPF.

## Verification & Testing

The following commands are used to verify the network configuration:

show ip interface brief
show ip route
show ip ospf neighbor
show ip dhcp binding
show access-lists
show vlan brief
show interfaces trunk

## Connectivity and security tests include:

- Verifying communication between staff networks across branches.
- Confirming that inter-branch traffic passes through Damascus.
- Testing DHCP address allocation.
- Verifying OSPF neighbor relationships.
- Confirming that Guest networks cannot access internal company networks.
- Testing SSH remote management.
## Tools

- Cisco Packet Tracer

