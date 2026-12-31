
# Lab 09 – VLAN Trunking Configuration

## Overview
In this lab, I learned how to configure VLAN Trunking on Cisco switches using Cisco Packet Tracer. Trunk links allow multiple VLANs to communicate across switches through a single physical connection.

## Objectives
- Understand VLAN Trunking.
- Configure VLANs on Cisco switches.
- Configure trunk ports between switches.
- Understand the difference between Access and Trunk ports.
- Verify trunk configuration using Cisco IOS commands.
- Test communication between devices in the same VLAN across different switches.

## What is VLAN Trunking?
VLAN Trunking is a method of carrying traffic from multiple VLANs over a single physical link between switches.

Trunk ports use IEEE 802.1Q (802.1Q) tagging to identify which VLAN each Ethernet frame belongs to.

## Access Port vs Trunk Port

| Access Port | Trunk Port |
|---|---|
| Carries traffic for one VLAN | Carries traffic for multiple VLANs |
| Usually connects to end devices | Usually connects switches |
| Frames are normally untagged | Frames are VLAN-tagged (except native VLAN traffic) |

## Devices Used
- Cisco 2960 Switches
- PCs
- Copper Straight-Through Cables
- Cisco Packet Tracer

## Basic Configuration Commands

### 1. Create VLANs
```bash
enable
configure terminal
vlan 10
name SALES
exit

vlan 20
name IT
exit
```

### 2. Configure Access Ports
```bash
interface fastEthernet 0/1
switchport mode access
switchport access vlan 10
exit
```

### 3. Configure Trunk Port
```bash
interface gigabitEthernet 0/1
switchport mode trunk
exit
```

### 4. Verify Trunk Configuration
```bash
show interfaces trunk
show vlan brief
show running-config
```

## Important Concepts

- **VLAN:** Divides a physical network into logical networks.
- **Trunk Port:** Carries multiple VLANs between switches.
- **Access Port:** Connects an end device to a specific VLAN.
- **802.1Q:** Standard used for VLAN tagging.
- **Native VLAN:** VLAN whose traffic is sent untagged over an 802.1Q trunk.

## Testing
- Verify VLAN creation on both switches.
- Verify trunk port status.
- Check that VLANs are allowed on the trunk.
- Test connectivity between PCs in the same VLAN across different switches.

## Learning Outcomes
After completing this lab, I understood how VLAN trunking works, how multiple VLANs share a single connection between switches, and how to verify trunk configuration using Cisco IOS commands.

## Tools
- Cisco Packet Tracer
- Cisco IOS CLI

## Author
Haider Ali

**Course:** CCNA Networking Practice
