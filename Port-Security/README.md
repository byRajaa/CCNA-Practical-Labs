# Switch Port Security & Hardening

## Overview

This lab demonstrates how to secure Cisco switch access ports using Port Security to prevent unauthorized devices from connecting to the network.

## Topology

- 1 Cisco 2960 Switch
- 3 PCs
- Single VLAN (VLAN 10 – HR)

## IP Addressing

Device  | IP Address  | Subnet Mask

PC1     | 172.16.10.11| 255.255.255.0

PC2     | 172.16.10.12| 255.255.255.0

PC3     | 172.16.10.13| 255.255.255.0

## Configuration

- Created VLAN 10 (HR).
- Configured access ports.
- Enabled Port Security on access interfaces.
- Set maximum allowed MAC addresses to 1 per port.
- Enabled Sticky MAC learning.
- Configured violation mode to Shutdown.

## Verification

### The following commands were used to verify the configuration:

show port-security

show port-security interface fa0/1

show port-security address

show mac address-table

show running-config

## Security Testing

- Generated traffic between PCs to allow the switch to learn MAC addresses.
- Verified that learned MAC addresses were recorded as secure sticky addresses.
- Tested the security violation behavior by connecting an unauthorized device to a secured port.
- Verified that the port entered the secure-shutdown state after a violation.

## Key Concepts

- Switch Port Security
- Sticky MAC Address Learning
- MAC Address Limiting
- Security Violation Modes
- Unauthorized Device Prevention
