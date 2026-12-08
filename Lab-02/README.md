# Lab 02 – Basic LAN Setup Using Cisco Packet Tracer

## 1. Overview

This lab focuses on creating a basic Local Area Network (LAN) using Cisco Packet Tracer.

In this practical, I connected four PCs to a Cisco Catalyst 2960 switch using a star topology. Static IPv4 addresses were assigned to each PC to establish communication within the same network.

Connectivity was verified using ICMP ping commands.

## 2. Learning Objectives

- Understand basic LAN architecture.
- Learn how a network switch works.
- Build a star topology.
- Connect multiple PCs using a Cisco switch.
- Configure static IPv4 addresses.
- Understand IP addressing and subnet masks.
- Verify connectivity using ICMP ping.
- Perform basic network troubleshooting.

## 3. Devices Used

| Device | Quantity |
|---|---:|
| Cisco Catalyst 2960 Switch | 1 |
| PCs | 4 |
| Copper Straight-Through Cables | 4 |

## 4. Network Topology

**Topology Type:** Star Topology

All four PCs are connected to a central Cisco Catalyst 2960 switch.

### Network Topology Diagram

![Lab 02 Network Topology](LAB-02-Topology.png.png)

## 5. IP Addressing Scheme

Static IPv4 addresses were configured on all four PCs.

| Device | IP Address | Subnet Mask |
|---|---|---|
| PC0 | 192.168.1.1 | 255.255.255.0 |
| PC1 | 192.168.1.2 | 255.255.255.0 |
| PC2 | 192.168.1.3 | 255.255.255.0 |
| PC3 | 192.168.1.4 | 255.255.255.0 |

### Network Information

- **Network Address:** 192.168.1.0/24
- **Subnet Mask:** 255.255.255.0
- **Default Gateway:** Not required for communication within this LAN.
- **IP Configuration:** Static

All four PCs belong to the same IPv4 subnet.

## 6. Physical Connections

Each PC was connected to the Cisco 2960 switch using Copper Straight-Through cables.

| End Device | Switch Interface |
|---|---|
| PC0 | Fa0/1 |
| PC1 | Fa0/2 |
| PC2 | Fa0/3 |
| PC3 | Fa0/4 |

## 7. Configuration Procedure

1. Open Cisco Packet Tracer.
2. Add one Cisco Catalyst 2960 switch.
3. Add four PCs to the workspace.
4. Connect each PC to the switch using Copper Straight-Through cables.
5. Open PC0 and navigate to Desktop → IP Configuration.
6. Assign IP address `192.168.1.1` and subnet mask `255.255.255.0`.
7. Configure the remaining PCs with their respective IP addresses.
8. Verify that all physical connections become active.
9. Open Command Prompt on PC0.
10. Execute ping commands to test connectivity with other PCs.

## 8. Connectivity Verification

Connectivity was tested from PC0 to the other three PCs using ICMP ping commands.

### Ping Commands

```bash
ping 192.168.1.2
ping 192.168.1.3
ping 192.168.1.4
```

### Ping Verification Screenshot

![Lab 02 Ping Verification](LAb-02-topology-ping.png.png)

### Connectivity Test Results

| Source | Destination | Result |
|---|---|---|
| PC0 | PC1 | Successful |
| PC0 | PC2 | Successful |
| PC0 | PC3 | Successful |

### Observed Results

- All three destination PCs responded successfully.
- ICMP connectivity was established.
- No packet loss was reported in the documented tests.

## 9. Role of the Network Switch

A Layer 2 switch connects multiple devices within a Local Area Network (LAN).

Its main functions include:

- Learning source MAC addresses.
- Maintaining a MAC address table.
- Forwarding Ethernet frames based on destination MAC addresses.
- Filtering frames when the destination MAC address is known.
- Flooding unknown unicast and broadcast frames within the same VLAN.

In this lab, the Cisco Catalyst 2960 switch provides connectivity between all four PCs.

## 10. Basic Network Troubleshooting

If a PC cannot communicate with another PC, check the following:

1. Physical Ethernet cable connections.
2. Switch interface status.
3. Correct IP address configuration.
4. Correct subnet mask.
5. Duplicate IP addresses.
6. Whether devices belong to the same VLAN.
7. Correct ping command and destination IP address.

## 11. Key Concepts Learned

- Local Area Network (LAN)
- Star Topology
- Cisco Catalyst 2960 Switch
- Layer 2 Switching
- Ethernet Connectivity
- Static IPv4 Addressing
- Subnet Masks
- MAC Address Learning
- ICMP and Ping
- Basic Network Troubleshooting

## 12. Lab Outcome

Successfully created and configured a basic Local Area Network using one Cisco Catalyst 2960 switch and four PCs.

All four devices were assigned static IPv4 addresses within the same subnet. Successful communication was verified from PC0 to PC1, PC2, and PC3 using ICMP ping tests.

## 13. Project Files

| File Name | Description |
|---|---|
| `LAB-02-Topology.png.png` | Network topology screenshot |
| `LAb-02-topology-ping.png.png` | Ping verification screenshot |
| `star topology.pkt` | Cisco Packet Tracer project file |
| `README.md` | Lab documentation |

## 14. Tools Used

- Cisco Packet Tracer
- Cisco Catalyst 2960 Switch
- IPv4 Networking
- ICMP Ping

---

**Lab 02 Successfully Completed!**
