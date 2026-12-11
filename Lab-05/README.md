# Lab 05 – Router Configuration and Physical Connections

## Overview

This lab focuses on physical network connectivity, router interface configuration, static IPv4 addressing, and network connectivity testing using Cisco Packet Tracer.

The practical demonstrates how to connect PCs, switches, and a Cisco router to establish communication within the same network and between different networks.

It also introduces ARP and ICMP protocols to understand how devices discover MAC addresses and verify network connectivity.

## Learning Objectives

- Understand basic router and switch connectivity.
- Establish physical connections between networking devices.
- Configure Cisco router interfaces.
- Assign static IPv4 addresses to PCs.
- Configure subnet masks and default gateways.
- Understand communication within the same network.
- Understand communication between different networks.
- Perform connectivity testing using Ping.
- Understand ARP and ICMP protocols.
- Verify router interface status.

## Network Topology

### Network Devices

- 1 × Cisco Router
- 1 × Cisco Switch (if used in the topology)
- 4 × PCs
- Ethernet cables for physical connectivity

### Network Architecture

| Device | Role |
|---|---|
| Router | Connects different IP networks |
| Switch | Connects devices within a LAN |
| PC0 | End device |
| PC1 | End device |
| PC2 | End device |
| PC3 | End device |

## Physical Connections

The networking devices were connected using appropriate Ethernet cables in Cisco Packet Tracer.

- Connected PCs to the network switches.
- Connected the switch to the router.
- Verified physical link status.
- Checked interface connectivity before configuration.

## Router Configuration

### Step 1 – Access Router CLI

Open the router CLI and enter privileged EXEC mode.

```bash
enable
configure terminal
```

### Step 2 – Configure Router Interfaces

Assign IPv4 addresses to the router interfaces according to the network topology.

```bash
interface gigabitEthernet 0/0
ip address <IP_ADDRESS> <SUBNET_MASK>
no shutdown
exit
```

Configure the second interface if required by the topology.

```bash
interface gigabitEthernet 0/1
ip address <IP_ADDRESS> <SUBNET_MASK>
no shutdown
exit
```

**Note:** Use the exact IP addresses and subnet masks configured in the Packet Tracer project.

### Step 3 – Verify Router Interfaces

```bash
show ip interface brief
```

Check the interface status and verify that the required interfaces are showing `up/up`.

## Static IPv4 Configuration

### Step 1 – Configure PC0, PC1, PC2 and PC3

For each PC:

1. Open the PC.
2. Select the Desktop tab.
3. Open IP Configuration.
4. Select Static.
5. Enter the assigned IPv4 address.
6. Enter the subnet mask.
7. Configure the correct default gateway.

### IP Configuration Table

| Device | IPv4 Address | Subnet Mask | Default Gateway |
|---|---|---|---|
| PC0 | As configured | As configured | Router IP |
| PC1 | As configured | As configured | Router IP |
| PC2 | As configured | As configured | Router IP |
| PC3 | As configured | As configured | Router IP |

## Network Connectivity Testing

### Step 1 – Same Network Communication

Test communication between PCs that belong to the same IP network.

From the PC Command Prompt:

```bash
ping <DESTINATION_PC_IP>
```

Successful replies indicate that devices can communicate within the same subnet.

### Step 2 – Different Network Communication

Test communication between PCs that belong to different IP networks.

```bash
ping <DESTINATION_PC_IP>
```

For successful communication between different networks:

- The source PC must have a correct default gateway.
- The destination PC must have a correct default gateway.
- Router interfaces must be configured and operational.
- The router must have connectivity to both networks.

### Step 3 – Verify ARP Table

Use the following command on a PC:

```bash
arp -a
```

ARP (Address Resolution Protocol) maps IPv4 addresses to MAC addresses within a local network.

### Step 4 – Understand ICMP

Ping uses ICMP (Internet Control Message Protocol) to test communication between network devices.

Common ICMP messages include:

- Echo Request
- Echo Reply

Successful Echo Replies indicate that the destination is responding to the connectivity test.

## Verification Commands

| Command | Purpose |
|---|---|
| `show ip interface brief` | Displays router interface status and IP addresses |
| `ping <IP_ADDRESS>` | Tests network connectivity |
| `arp -a` | Displays the ARP cache |
| `ipconfig` | Displays PC network configuration |

## Troubleshooting

If network connectivity fails, check the following:

- Verify physical cable connections.
- Check switch and router interface status.
- Confirm router interface configuration.
- Ensure `no shutdown` is configured.
- Verify PC IPv4 addresses.
- Check subnet masks.
- Confirm default gateway settings.
- Ensure devices are connected to the correct network.
- Use Ping to identify connectivity issues.
- Check ARP entries using `arp -a`.

## Key Networking Concepts

| Concept | Description |
|---|---|
| Router | A Layer 3 device that forwards packets between networks. |
| Switch | A Layer 2 device that connects devices within a LAN. |
| Static IP | An IPv4 address manually assigned to a device. |
| Subnet Mask | Identifies the network and host portions of an IP address. |
| Default Gateway | Provides access to other IP networks. |
| ARP | Resolves IPv4 addresses into MAC addresses. |
| ICMP | Supports network diagnostics and error reporting. |
| Ping | Tests IP connectivity using ICMP Echo messages. |

## Lab Outcome

Successfully completed the physical connectivity and basic router configuration practical.

- Established physical connections between networking devices.
- Configured router interfaces.
- Assigned static IPv4 addresses to four PCs.
- Tested communication within the same network.
- Tested communication between different networks.
- Explored ARP and ICMP protocols.
- Verified network connectivity using Ping.

## Project Files

| File | Description |
|---|---|
| `Lab-05.pkt` | Cisco Packet Tracer project |
| `topology.png` | Network topology |
| `router-config.png` | Router interface configuration |
| `ip-configuration.png` | Static IPv4 configuration |
| `same-network-ping.png` | Same network connectivity test |
| `different-network-ping.png` | Different network connectivity test |
| `arp-table.png` | ARP table verification |

## Tools and Technologies

- Cisco Packet Tracer
- Cisco Router
- Cisco Switch
- IPv4 Addressing
- Static IP Configuration
- Ethernet Connectivity
- ARP
- ICMP
- Ping
- Cisco IOS CLI
- ## Network Topology

![Network Topology](screenshots/topology.png)

## Router Configuration

![Router Configuration](screenshots/router-config.png)

## Static IP Configuration

![Static IP Configuration](screenshots/ip-configuration.png)

## Connectivity Testing

### Same Network

![Same Network Ping](screenshots/same-network-ping.png)

### Different Network

![Different Network Ping](screenshots/different-network-ping.png)

## ARP Verification

![ARP Table](screenshots/arp-table.png)

## Learning Path

**CCNA 200-301 – Networking Fundamentals and IP Connectivity**

---

**Hands-on Networking Practice | Cisco Packet Tracer | CCNA 200-301**
