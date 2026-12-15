# Lab 07 – Communication Between Two Different Networks

## Overview

This lab demonstrates communication between two different IPv4 networks using a Cisco router in Cisco Packet Tracer.

The network consists of two LANs connected through a router. Each LAN contains one switch and two PCs. The router enables communication between devices on different networks using its directly connected interfaces.

This practical focuses on router interface configuration, default gateways, IPv4 addressing, routing tables, ICMP, ARP, and network connectivity troubleshooting.

## Network Topology

**Devices Used:**
- 1 Cisco 1941 Router
- 2 Cisco 2960 Switches
- 4 PCs
- Ethernet cables

**Network Diagram:**

```text
PC0 ──┐
      ├── SW1 ─── R1 ─── SW2 ──┬── PC2
PC1 ──┘                        └── PC3
```

- LAN 1: `192.168.10.0/24`
- LAN 2: `192.168.20.0/24`

## IP Addressing Scheme

| Device | Interface | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|---|
| R1 | G0/0 | 192.168.10.1 | 255.255.255.0 | — |
| R1 | G0/1 | 192.168.20.1 | 255.255.255.0 | — |
| PC0 | FastEthernet0 | 192.168.10.11 | 255.255.255.0 | 192.168.10.1 |
| PC1 | FastEthernet0 | 192.168.10.12 | 255.255.255.0 | 192.168.10.1 |
| PC2 | FastEthernet0 | 192.168.20.11 | 255.255.255.0 | 192.168.20.1 |
| PC3 | FastEthernet0 | 192.168.20.12 | 255.255.255.0 | 192.168.20.1 |

## Lab Objectives

- Understand communication between two different IPv4 networks.
- Configure router interfaces with static IPv4 addresses.
- Configure PCs with static IP addresses.
- Understand the role of a default gateway.
- Verify router interfaces using CLI commands.
- Understand directly connected routes.
- Test connectivity using the `ping` command.
- Analyze ARP and ICMP packets in Simulation Mode.
- Perform basic network troubleshooting.

## Step 1 – Device Setup and Physical Connections

Added the router, switches, and four PCs in Cisco Packet Tracer.

Connected:
- PC0 and PC1 to SW1.
- SW1 to router interface G0/0.
- Router interface G0/1 to SW2.
- PC2 and PC3 to SW2.

## Step 2 – Router Configuration

Configured the router hostname and IPv4 addresses.

```bash
enable
configure terminal
hostname R1

interface g0/0
ip address 192.168.10.1 255.255.255.0
no shutdown
exit

interface g0/1
ip address 192.168.20.1 255.255.255.0
no shutdown
exit

end
```

## Step 3 – Verify Router Interfaces

Used the following commands:

```bash
show ip interface brief
show running-config
```

Both router interfaces should display:

- Status: up
- Protocol: up

## Step 4 – PC Static IPv4 Configuration

Configured all four PCs with their respective IP addresses, subnet masks, and default gateways.

**LAN 1:**
- PC0: `192.168.10.11`
- PC1: `192.168.10.12`
- Gateway: `192.168.10.1`

**LAN 2:**
- PC2: `192.168.20.11`
- PC3: `192.168.20.12`
- Gateway: `192.168.20.1`

## Step 5 – Connectivity Testing Using Ping

Used the `ping` command to test communication.

**Same Network Connectivity:**

```bash
ping 192.168.10.12
ping 192.168.20.12
```

**Different Network Connectivity:**

```bash
ping 192.168.20.11
ping 192.168.20.12
```

**Default Gateway Testing:**

From LAN 1:

```bash
ping 192.168.10.1
```

From LAN 2:

```bash
ping 192.168.20.1
```

Successful replies confirm connectivity between the tested devices.

## Step 6 – ARP and ICMP Packet Analysis

Used Simulation Mode in Cisco Packet Tracer to observe ARP and ICMP packets.

**ARP (Address Resolution Protocol):**

- Resolves an IPv4 address to a MAC address on the local network.
- Helps a PC discover the MAC address of its default gateway.
- The router may use ARP to discover the destination PC's MAC address on the remote LAN.

**ICMP (Internet Control Message Protocol):**

- Used by the `ping` command.
- Sends Echo Request packets.
- Receives Echo Reply packets.
- Helps verify network connectivity.

**Different Network Communication Process:**

1. PC0 checks whether the destination is on its local network.
2. PC0 identifies its default gateway.
3. PC0 uses ARP to discover the gateway's MAC address if needed.
4. The router receives the packet.
5. The router checks its routing table.
6. The router forwards the packet through G0/1.
7. The destination PC receives the ICMP Echo Request.
8. The destination PC sends an Echo Reply.

## Step 7 – Router Routing Table Verification

Used:

```bash
show ip route
```

Expected directly connected routes:

```text
C 192.168.10.0/24 is directly connected, GigabitEthernet0/0
C 192.168.20.0/24 is directly connected, GigabitEthernet0/1
```

**Important:** Both networks are directly connected to the router, so no static or dynamic routing protocol is required for this topology.

## Important Networking Concepts

| Concept | Explanation |
|---|---|
| Router | Connects different IP networks. |
| Switch | Connects devices within a LAN. |
| Default Gateway | The router address used to reach other networks. |
| IPv4 Address | Identifies a device on an IP network. |
| Subnet Mask | Identifies the network and host portions of an IP address. |
| ARP | Resolves local IPv4 addresses to MAC addresses. |
| ICMP | Supports network diagnostics, including ping. |
| Routing Table | Stores routes used by the router to forward packets. |

## Troubleshooting Commands

```bash
show ip interface brief
show ip route
show running-config
show interfaces g0/0
show interfaces g0/1
```

On PCs:

```bash
ipconfig
arp -a
ping 192.168.10.1
```

Common issues:
- Incorrect IP address.
- Incorrect subnet mask.
- Incorrect default gateway.
- Router interfaces not enabled.
- Incorrect cable connections.
- Devices connected to incorrect switch ports.

## Learning Outcomes

After completing this lab, I learned how to:

- Build a network containing two separate LANs.
- Configure router interfaces with IPv4 addresses.
- Assign static IP addresses to multiple PCs.
- Understand how default gateways work.
- Verify directly connected routes.
- Test communication between same and different networks.
- Analyze ARP and ICMP packets using Simulation Mode.
- Troubleshoot basic network connectivity issues.

## Tools Used

- Cisco Packet Tracer
- Cisco IOS CLI
- IPv4 Addressing
- ICMP
- ARP

## Conclusion

This lab provided practical experience in connecting two different IPv4 networks through a Cisco router. It demonstrated how routers use directly connected routes and default gateways to forward packets between LANs. Connectivity was tested using ping, while ARP and ICMP packet behavior was studied through Simulation Mode.
