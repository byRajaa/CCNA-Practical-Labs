 # OSPF Dynamic Routing

## Overview

This lab demonstrates dynamic routing using OSPF (Open Shortest Path First) in a multi-branch enterprise network using Cisco Packet Tracer.

The topology consists of three routers representing the Main Office (HQ), Branch 1, and Branch 2. Each router connects to a separate LAN, with serial links providing connectivity between the routers.

## Network Design

- Three Cisco routers.
- Three LAN networks.
- Serial connections between routers.
- End devices connected to each branch LAN.

## IP Addressing

- HQ LAN: "192.168.10.0/24"
- Branch 1 LAN: "192.168.20.0/24"
- Branch 2 LAN: "192.168.30.0/24"
- WAN links: "10.0.0.0/30", "10.0.0.4/30", "10.0.0.8/30"

## Configuration

- Router interface IP addressing.
- OSPF Process ID: "1".
- Router IDs configuration.
- OSPF Area 0.
- Network advertisement using wildcard masks.

## Verification

- "show ip interface brief"
- "show ip route"
- "show ip ospf neighbor"
- Ping tests between different branch networks.

## Objective

To understand dynamic routing, OSPF neighbor adjacency formation, and automatic route learning between multiple enterprise networks.

Tool: Cisco Packet Tracer
