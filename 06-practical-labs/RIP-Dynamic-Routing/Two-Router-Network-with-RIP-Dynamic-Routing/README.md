# Two Router Network with RIP Dynamic Routing

## Overview
This lab demonstrates how to configure **RIP (Routing Information Protocol)** to enable communication between two routers and multiple LAN networks.

Two Cisco 1841 routers are connected through a shared network, with each router providing connectivity to its respective LAN. RIP dynamic routing is configured to exchange routing information automatically, allowing devices across different networks to communicate.

## Network Topology

The network consists of:
- 2 Cisco 1841 Routers
- 2 Cisco 2960 Switches
- 6 PCs
- 3 IP Networks
- RIP Dynamic Routing

![Network Topology](Screenshots/Network-Topology.png)

## IP Addressing

### Router 1

| Interface | IP Address |
|---|---|
| FastEthernet 0/1 | 192.168.10.1 |
| FastEthernet 0/2 | 192.168.20.1 |

### Router 2

| Interface | IP Address |
|---|---|
| FastEthernet 0/1 | 192.168.30.1 |
| FastEthernet 0/0 | 192.168.20.2 |

## Routing Protocol

**Protocol:** RIP (Routing Information Protocol)

RIP is used to exchange routing information between the two routers dynamically. Instead of manually configuring static routes, both routers learn about remote networks through RIP advertisements.

## Lab Objectives

- Configure IP addresses on router interfaces.
- Establish connectivity between two routers.
- Configure RIP dynamic routing.
- Advertise directly connected networks using RIP.
- Enable communication between different LAN networks.
- Verify connectivity using the `ping` command.

## Verification

After configuring RIP, connectivity was tested using the `ping` command between devices located in different LAN networks.

The ping test helped verify whether the routers had successfully learned the remote network routes and whether end-to-end communication was working.

## Troubleshooting Experience

During the connectivity testing, one device initially failed to respond to the ping command.

After investigating the issue, I checked the PC's IP configuration and discovered that the destination IP address I was trying to ping was incorrect.

After identifying the correct IP address, I was able to continue the connectivity testing.

**Lesson Learned:**
- Always verify the destination IP address before troubleshooting routing problems.
- Check PC IP configuration, subnet mask, and default gateway.
- Use `show ip route` to verify learned routes.
- Use `show ip protocols` to check RIP configuration.
- Use `ping` to test network connectivity.

## Commands Used

```cisco
show ip interface brief
show ip route
show ip protocols
ping
```

## Skills Practiced

- RIP Dynamic Routing
- Router Interface Configuration
- IPv4 Addressing
- LAN Connectivity
- Routing Table Verification
- Network Troubleshooting
- Cisco IOS CLI

## Tools Used

- Cisco Packet Tracer
- Cisco 1841 Routers
- Cisco 2960 Switches

## Conclusion

This lab provided practical experience with RIP dynamic routing and communication between multiple LAN networks. I also learned the importance of checking IP addressing carefully when troubleshooting connectivity issues.