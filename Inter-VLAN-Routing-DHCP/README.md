# Inter-VLAN Routing & DHCP

# Project Overview

This project demonstrates how to configure Inter-VLAN Routing using the Router-on-a-Stick method and implement DHCP to automatically assign IP addresses to network devices.

Network Topology

# The network consists of:

- 1 Cisco 1941 Router
- 1 Cisco 2960 Switch
- 4 PCs

# Network Design

Department| VLAN ID|     Network     | Default Gateway
   HR     |   10   | 192.168.10.0/24 | 192.168.10.1
   IT     |   20   | 192.168.20.0/24 | 192.168.20.1

# Configurations

- Created VLAN 10 (HR) and VLAN 20 (IT).
- Assigned switch access ports to the appropriate VLANs.
- Configured an 802.1Q Trunk link between the switch and router.
- Configured Router-on-a-Stick using router subinterfaces.
- Configured DHCP pools for both VLANs.
- Enabled automatic IP address assignment for all PCs.

# Verification

The following tests were performed:

- Verified VLAN assignments and trunk configuration.
- Verified DHCP address allocation.
- Tested connectivity within and between VLANs.
- Confirmed successful communication between both departments.

# Tools Used

- Cisco Packet Tracer
- Cisco IOS CLI

Project Files

The Packet Tracer file and configuration screenshots are included in this repository.
