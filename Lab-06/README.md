# Lab 06 – Basic Cisco Router Configuration

## Overview

This lab focuses on basic Cisco router configuration and network connectivity using Cisco Packet Tracer.

The practical demonstrates how to configure a Cisco router, secure device access, assign IPv4 addresses, activate router interfaces, and establish communication between network devices.

It also covers essential networking concepts such as ARP, ICMP, default gateway, ping testing, and configuration management.

## Objectives

- Understand Cisco router CLI and configuration modes.
- Configure router hostname.
- Set enable secret and console passwords.
- Configure a Message of the Day (MOTD) banner.
- Assign an IPv4 address to a router interface.
- Activate router interfaces using the `no shutdown` command.
- Configure static IPv4 addresses on PCs.
- Understand the role of a default gateway.
- Test network connectivity using ICMP ping.
- Understand ARP and MAC address resolution.
- Verify router and switch configurations.
- Save router configuration to NVRAM.

## Network Topology

**Devices Used:**

| Device | Quantity |
|---|---:|
| Cisco 1941 Router | 1 |
| Cisco 2960 Switch | 1 |
| PCs | 2 |
| Copper Straight-Through Cables | 3 |

**Physical Connections:**

- Router G0/0 → Switch F0/1
- PC0 Fa0 → Switch F0/2
- PC1 Fa0 → Switch F0/3

## IP Addressing Scheme

| Device | Interface | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|---|
| R1 | G0/0 | 192.168.10.1 | 255.255.255.0 | N/A |
| PC0 | Fa0 | 192.168.10.10 | 255.255.255.0 | 192.168.10.1 |
| PC1 | Fa0 | 192.168.10.11 | 255.255.255.0 | 192.168.10.1 |

**Network Address:** `192.168.10.0/24`

## Router Configuration

### 1. Basic Router Setup

```cisco
enable
configure terminal
hostname R1
```

### 2. Enable Secret Password

```cisco
enable secret CCNA123
```

### 3. Console Password Configuration

```cisco
line console 0
password CCNA123
login
exit
```

### 4. MOTD Banner Configuration

```cisco
banner motd #Unauthorized Access Prohibited!#
```

### 5. Router Interface Configuration

```cisco
interface gigabitEthernet 0/0
ip address 192.168.10.1 255.255.255.0
no shutdown
exit
```

## PC Configuration

Configured static IPv4 addresses on both PCs through:

`PC → Desktop → IP Configuration → Static`

- PC0: `192.168.10.10/24`
- PC1: `192.168.10.11/24`
- Default Gateway for both PCs: `192.168.10.1`

## Connectivity Testing

### 1. PC0 to Router

```bash
ping 192.168.10.1
```

### 2. PC0 to PC1

```bash
ping 192.168.10.11
```

### 3. PC1 to PC0

```bash
ping 192.168.10.10
```

**Expected Result:** Successful ICMP Echo Replies confirm connectivity between the devices.

## Networking Concepts

### ARP (Address Resolution Protocol)

ARP resolves an IPv4 address into its corresponding MAC address within a local network.

Commands:

```bash
arp -a
```

Router verification:

```cisco
show ip arp
```

### ICMP (Internet Control Message Protocol)

ICMP is used for network connectivity testing and error reporting. The `ping` command uses ICMP Echo Request and Echo Reply messages.

### Default Gateway

A default gateway is the router interface that forwards traffic from a local network to other networks.

## Verification Commands

| Command | Purpose |
|---|---|
| `show running-config` | Displays current router configuration |
| `show startup-config` | Displays saved configuration |
| `show ip interface brief` | Displays router interface status |
| `show ip route` | Displays the routing table |
| `show ip arp` | Displays ARP entries |
| `show mac address-table` | Displays switch MAC address table |

## Saving Configuration

Saved the router configuration to NVRAM:

```cisco
enable
copy running-config startup-config
```

The startup configuration preserves the saved settings across router restarts.

## Learning Outcomes

After completing this lab, I learned how to:

- Configure a Cisco router using CLI.
- Apply basic router access security.
- Configure and activate router interfaces.
- Assign static IPv4 addresses to end devices.
- Understand subnet masks and default gateways.
- Test network connectivity using ICMP.
- Understand ARP and MAC address resolution.
- Verify network configurations using Cisco IOS commands.
- Save router configurations to NVRAM.

## Troubleshooting

Common issues and their solutions:

| Problem | Possible Solution |
|---|---|
| Ping request timed out | Check IP address and physical connections |
| Router interface down | Use `no shutdown` |
| Incorrect gateway | Configure the correct default gateway |
| Wrong subnet mask | Verify IPv4 subnet configuration |
| PC communication failure | Check ARP entries and device connectivity |

## Tools Used

- Cisco Packet Tracer
- Cisco IOS Command-Line Interface (CLI)

## Project File

`Lab-06.pkt` – Cisco Packet Tracer practical file.

## Conclusion

This lab provided practical experience in basic Cisco router configuration, device security, IPv4 addressing, and LAN connectivity testing. It established a foundation for advanced networking concepts, including static routing and communication between different networks.

---

**CCNA Practical Learning – Lab 06 Completed**
