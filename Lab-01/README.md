
# CCNA Lab 01 – PC-to-PC Connectivity Using Ethernet

## Overview
This lab demonstrates how to establish communication between two computers using an Ethernet connection in Cisco Packet Tracer.

## Objectives
- Understand basic Ethernet connectivity.
- Configure static IP addresses on two PCs.
- Understand IP addressing and subnet masks.
- Verify network connectivity using the Ping command.

## Tools & Technologies
- Cisco Packet Tracer
- Ethernet Cable
- IPv4 Addressing
- ICMP Ping

## Network Topology
Two PCs are directly connected using an Ethernet cable to establish communication.

![Network Topology](Topology.png)

## IP Address Configuration

| Device | IP Address | Subnet Mask |
|---|---|---|
| PC-1 | 192.168.1.1 | 255.255.255.0 |
| PC-2 | 192.168.1.2 | 255.255.255.0 |

### PC-1 Configuration
![PC-1 IP Configuration](PC-1%20IP-Configuration.png)

### PC-2 Configuration
![PC-2 IP Configuration](PC-2%20IP-Configuration.png)

## Connectivity Verification

Connectivity was tested using the Ping command from PC-1 to PC-2.

```bash
ping 192.168.1.2
```

### Ping Test Result
![Ping Verification](Ping-Verification.png)

**Result:** Successful communication was established between both PCs.

## Files Included

| File Name | Description |
|---|---|
| Lab-1.pkt | Cisco Packet Tracer project file |
| PC-1 IP-Configuration.png | PC-1 IP settings |
| PC-2 IP-Configuration.png | PC-2 IP settings |
| Ping-Verification.png | Connectivity test result |
| Topology.png | Network topology diagram |
| README.md | Lab documentation |

## Key Learning Outcomes
- Basic LAN communication
- Ethernet connectivity
- Static IPv4 configuration
- Subnet mask configuration
- Ping and connectivity verification

## Lab Status
Completed Successfully.

---

**Learning Journey:** CCNA Networking Labs  
**Practical Tool:** Cisco Packet Tracer
