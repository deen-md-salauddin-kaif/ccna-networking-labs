# Multi-Router OSPF Routing Lab

## Overview

This project demonstrates a multi-router network topology using **Open Shortest Path First (OSPF)** as a dynamic routing protocol in Cisco Packet Tracer.

The network consists of multiple routers, switches, and PCs connected through different LAN and WAN networks. OSPF is configured on multiple routers to exchange routing information dynamically and enable communication between different networks.

The main objective of this lab is to understand how OSPF works in a multi-router environment and how to troubleshoot routing problems using Cisco IOS commands.

## Network Topology

The topology includes:

- Multiple Cisco routers connected through point-to-point networks.
- Multiple switches connecting end devices.
- Several LAN networks with different IP subnets.
- WAN links connecting routers.
- OSPF dynamic routing for exchanging network information.

![Network Topology](Scrrenshots/Network-Topology.png)

## IP Addressing

The topology uses different IP networks for LAN and router-to-router connections.

| Network | IP Address / Subnet |
|---|---|
| LAN A | 10.10.10.0 |
| LAN B | 20.10.10.0 |
| Router Link 1 | 172.168.10.0 |
| Router Link 2 | 175.10.10.0 |
| Router Link 3 | 150.10.10.0 |
| LAN C | 192.168.10.0 |
| LAN D | 193.168.10.0 |
| LAN E | 200.168.10.0 |


## Routing Protocol: OSPF

**Open Shortest Path First (OSPF)** is a dynamic link-state routing protocol used to exchange routing information between routers.

In this lab, OSPF is configured on multiple routers so that they can:

- Discover routes to remote networks.
- Exchange routing information dynamically.
- Build routing tables.
- Calculate the best available paths using the shortest-path algorithm.
- Provide connectivity between different LAN networks.

### How OSPF Works in This Lab

1. OSPF is enabled on the participating routers.
2. Routers establish OSPF neighbor relationships through their connected links.
3. They exchange routing information.
4. Each router learns about remote networks.
5. PCs from different LAN networks can communicate through the routers.

## Practical Implementation

The following tasks were performed:

- Created the network topology in Cisco Packet Tracer.
- Connected multiple routers using WAN links.
- Connected switches and PCs to the routers.
- Configured IP addresses on router interfaces.
- Configured OSPF on multiple routers.
- Verified routing information using Cisco IOS commands.
- Tested connectivity between different LAN networks.
- Troubleshot an IP addressing issue.

## Troubleshooting and Problem Solving

### Problem: Destination Host Unreachable

During the initial connectivity test, I tried to ping PC-C1 from PC-A1.

However, the ping was unsuccessful, and I received the following error:

```text
Destination Host Unreachable
```

### Investigation

Instead of randomly changing configurations, I started troubleshooting the routing path.

1. Checked the connectivity using the `ping` command.
2. Inspected the routing table on the routers using:

```bash
show ip route
```

3. While checking the routing information, I discovered that Router 3 had an incorrectly configured IP address on its FastEthernet0/0 (Fa0/0) interface.

### Solution

- Identified the incorrect IP address on Router 3's Fa0/0 interface.
- Corrected the interface IP address.
- Rechecked the routing information.
- Tested connectivity again between the PCs.

After correcting the IP addressing issue, I resolved the connectivity problem.

### Lesson Learned

This troubleshooting experience helped me understand the importance of checking interface IP configurations and routing tables when diagnosing network connectivity problems.

The `show ip route` command is particularly useful for identifying routing issues in multi-router networks.

## Important Cisco IOS Commands

| Command | Purpose |
|---|---|
| `show ip interface brief` | Checks interface IP addresses and status. |
| `show ip route` | Displays the routing table. |
| `show ip ospf neighbor` | Displays OSPF neighbor relationships. |
| `show ip protocols` | Displays routing protocol information. |
| `show ip ospf database` | Displays the OSPF link-state database. |
| `ping <IP-address>` | Tests connectivity between devices. |
| `traceroute <IP-address>` | Traces the path to a destination. |

## Skills Gained

- Multi-Router Network Configuration
- OSPF Dynamic Routing
- IP Addressing and Subnetting
- LAN and WAN Connectivity
- Cisco IOS CLI
- Routing Table Analysis
- Network Troubleshooting
- Connectivity Verification

## Conclusion

This lab provided practical experience with OSPF dynamic routing in a multi-router environment. I learned how routers exchange routing information and enable communication between different networks. I also improved my troubleshooting skills by identifying and correcting an incorrect interface IP address using the `show ip route` command.

## Author

Deen Md. Salauddin Kaif