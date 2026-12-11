# Lab 03 – Static IP Addressing and DHCP Configuration

## Overview

This lab demonstrates the configuration of Static IP Addressing and Dynamic Host Configuration Protocol (DHCP) on two separate LAN networks connected through a Cisco 1941 Router using Cisco Packet Tracer.

The first LAN uses manually assigned static IPv4 addresses, while the second LAN uses DHCP to automatically assign IP addresses to client devices.

The router acts as the default gateway for both networks and enables communication between different subnets.

## Learning Objectives

- Understand Static IP Addressing and DHCP.
- Configure IPv4 addresses on router interfaces.
- Configure a DHCP pool on a Cisco router.
- Configure DHCP excluded addresses.
- Assign default gateways to client devices.
- Verify automatic DHCP address allocation.
- Test communication between different networks.
- Understand inter-network routing.

## Network Topology

**Network Devices:**
- 1 × Cisco 1941 Router
- 2 × Cisco 2960 Switches
- 6 × PCs
- 2 × Separate LAN Networks

### Network Architecture

| Network | Addressing Method | Network Address |
|---|---|---|
| LAN 1 | Static IP | 192.168.1.0/24 |
| LAN 2 | DHCP | 192.168.2.0/24 |

## IP Addressing Configuration

### LAN 1 – Static IP Addressing

The first LAN uses manually configured IPv4 addresses.

| Device | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|
| Router G0/0 | 192.168.1.1 | 255.255.255.0 | N/A |
| PC0 | 192.168.1.10 | 255.255.255.0 | 192.168.1.1 |
| PC1 | 192.168.1.11 | 255.255.255.0 | 192.168.1.1 |
| PC2 | 192.168.1.12 | 255.255.255.0 | 192.168.1.1 |

### LAN 2 – DHCP Addressing

The second LAN receives IPv4 addresses automatically from the router's DHCP server.

| Device | IP Address | Addressing Method |
|---|---|---|
| Router G0/1 | 192.168.2.1 | Static |
| PC3 | 192.168.2.11 | DHCP |
| PC4 | 192.168.2.12 | DHCP |
| PC5 | 192.168.2.13 | DHCP |

**Subnet Mask:** `255.255.255.0`

**Default Gateway:** `192.168.2.1`

## Router Configuration

### Step 1 – Configure Router Interfaces

```bash
enable
configure terminal

interface gigabitEthernet 0/0
ip address 192.168.1.1 255.255.255.0
no shutdown
exit

interface gigabitEthernet 0/1
ip address 192.168.2.1 255.255.255.0
no shutdown
exit
```

### Step 2 – Configure DHCP

Exclude the first ten IP addresses from DHCP allocation.

```bash
ip dhcp excluded-address 192.168.2.1 192.168.2.10

ip dhcp pool LAN2
network 192.168.2.0 255.255.255.0
default-router 192.168.2.1
exit
```

### Step 3 – Configure Client PCs

**LAN 1 – Static Configuration**

1. Open the PC Desktop tab.
2. Select IP Configuration.
3. Enter the assigned IPv4 address.
4. Enter the subnet mask.
5. Configure the default gateway as `192.168.1.1`.

**LAN 2 – DHCP Configuration**

1. Open the PC Desktop tab.
2. Select IP Configuration.
3. Select DHCP.
4. Verify that each PC receives an IP address automatically.

## Verification and Testing

### Step 1 – Verify Router Interfaces

```bash
show ip interface brief
```

Verify that both router interfaces are operational and display `up/up`.

### Step 2 – Verify DHCP Configuration

```bash
show ip dhcp pool
show ip dhcp binding
```

Confirm that DHCP has assigned the expected IP addresses to client PCs.

### Step 3 – Test Network Connectivity

From PC3, open Command Prompt and execute:

```bash
ping 192.168.2.1
ping 192.168.1.1
ping 192.168.1.10
ping 192.168.2.12
```

Successful ICMP replies confirm connectivity between the devices and both LAN networks.

## Troubleshooting

If DHCP or network connectivity fails, check the following:

- Verify router interface IP addresses.
- Ensure both router interfaces are enabled using `no shutdown`.
- Check interface status using `show ip interface brief`.
- Verify PC IP addresses and subnet masks.
- Confirm the correct default gateway configuration.
- Check DHCP pool and excluded address configuration.
- Verify DHCP assignments using `show ip dhcp binding`.
- Ensure LAN 2 PCs are configured to obtain IP addresses through DHCP.

## Key Networking Concepts

| Concept | Description |
|---|---|
| Static IP Addressing | Manually assigning IP addresses to network devices. |
| DHCP | Automatically assigning IP addresses and network settings to clients. |
| DHCP Excluded Address | Preventing specific IP addresses from being assigned by DHCP. |
| Default Gateway | Providing a path to destinations outside the local network. |
| Inter-Network Routing | Enabling communication between different IP networks through a router. |
| ICMP | Protocol used by tools such as Ping to test network connectivity. |

## Lab Outcome

Successfully configured two separate LAN networks using Static IP Addressing and DHCP.

- LAN 1 successfully uses static IPv4 configuration.
- LAN 2 successfully
