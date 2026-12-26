#    Switch Redundancy & STP Basics

## Overview

This lab demonstrates Layer 2 network redundancy and the role of Spanning Tree Protocol (STP) in preventing switching loops.

Three Cisco 2960 switches are connected in a triangular topology to provide redundant paths between switches.

 ## Objectives

- Create and configure VLANs.
- Configure Access and Trunk ports.
- Understand Root Bridge election.
- Identify Root, Designated, and Alternate ports.
- Observe STP Blocking and Forwarding states.
- Test network recovery after a link failure.

## Network Topology

- 3 × Cisco 2960 Switches
- 4 × PCs
- VLAN 10 – HR
- VLAN 20 – IT
- Three inter-switch links forming a triangle.

SW1 is configured as the Root Bridge.

## STP Configuration

The Root Bridge is configured using:

spanning-tree vlan 10,20 root primary

STP automatically selects the appropriate port roles and states to prevent Layer 2 loops.

## Verification Commands


show vlan brief

show interfaces trunk

show spanning-tree vlan 10

show spanning-tree vlan 20


## Testing

1. Verify the Root Bridge election.
2. Identify the Root Port and Alternate Blocking Port.
3. Disconnect the primary link.
4. Observe STP convergence and the activation of the alternate path.
5. Restore the link and verify the STP port states.

## Key Concepts

- Spanning Tree Protocol (STP)
- Root Bridge Election
- Root Port
- Designated Port
- Alternate Port
- Forwarding and Blocking States
- Redundancy and Failover

## Tools

Cisco Packet Tracer
