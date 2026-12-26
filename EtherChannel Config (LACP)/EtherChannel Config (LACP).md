 # EtherChannel Configuration (LACP)

## Overview

This lab demonstrates EtherChannel configuration using LACP (Link Aggregation Control Protocol) between two Cisco switches.

Two physical links are bundled into one logical connection to improve link utilization, provide redundancy, and simplify network management.

## Network Topology

- 2 × Cisco 2960 Switches
- 4 × PCs
- 2 physical links between switches
- EtherChannel using LACP
- VLAN 10 – HR
- VLAN 20 – IT

 ## IP Addressing

Device| VLAN | IP Address| Subnet Mask

PC1   | 10   |10.10.10.11| 255.255.255.0

PC4   | 10   |10.10.10.12| 255.255.255.0

PC2   | 20   |10.10.20.11| 255.255.255.0

PC3   | 20   |10.10.20.12| 255.255.255.0

## Configuration Objectives

- Create VLANs on both switches.
- Configure Access and Trunk ports.
- Configure EtherChannel using LACP.
- Bundle Fa0/1 and Fa0/2 into Port-Channel 1.
- Allow VLANs 10 and 20 over the EtherChannel.

## Verification Commands

show etherchannel summary

show interfaces trunk

 ## Testing

- Verify EtherChannel formation.
- Verify VLAN connectivity between devices in the same VLAN.
- Disconnect one physical link and observe EtherChannel operation.
- Verify that connectivity remains available through the remaining link.

## Key Concepts

- EtherChannel
- LACP
- Link Aggregation
- Port-Channel
- Trunking
- Redundancy
- Load Balancing

## Tools

Cisco Packet Tracer
