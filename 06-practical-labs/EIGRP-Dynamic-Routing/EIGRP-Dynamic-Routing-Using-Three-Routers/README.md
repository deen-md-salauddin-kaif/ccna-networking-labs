# EIGRP Dynamic Routing Using Three Routers

## 1. Overview

This lab demonstrates the configuration of Enhanced Interior Gateway Routing Protocol (EIGRP) using three Cisco routers in a multi-router network topology.

The network consists of three routers, two switches, six PCs, and multiple LAN and inter-router connections. EIGRP is configured to enable dynamic route exchange between the connected networks.

The main goal of this lab is to establish end-to-end communication between devices located in different LAN networks and understand how EIGRP facilitates dynamic routing.

## 2. Objectives

- Understand the fundamentals of EIGRP dynamic routing.
- Configure EIGRP on three Cisco routers.
- Assign IP addresses to router interfaces.
- Establish routing relationships between routers.
- Verify EIGRP neighbor relationships.
- Examine the routing table using `show ip route`.
- Test connectivity between devices in different LAN networks.
- Identify and troubleshoot IP addressing and connectivity issues.

## 3. Network Topology

The network consists of:

- 3 × Cisco 1841 Routers
- 2 × Cisco 2960 Switches
- 6 × PCs
- 3 × Laptops
- Ethernet connections between routers, switches, and end devices.

![EIGRP Network Topology](Screenshots/EIGRP-Dynamic-Network-Topology.png)

### Network Addressing

| Network Segment | IP Address |
|---|---|
| Router0 – Router1 | 110.150.10.0 |
| Router0 – Router2 | 130.168.10.0 |
| Left LAN | 192.168.20.0 |
| Right LAN | 192.168.10.0 |

### Router Interface IP Addresses

| Router | Interface | IP Address |
|---|---|---|
| Router0 | Fa0/0 | 110.150.10.1 |
| Router0 | Fa0/1 | 130.168.10.1 |
| Router1 | Fa0/0 | 110.150.10.2 |
| Router1 | Fa0/1 | 192.168.20.1 |
| Router2 | Fa0/1 | 130.168.10.2 |
| Router2 | Fa0/0 | 192.168.10.1 |

## 4. EIGRP Configuration

EIGRP was configured on all three routers to exchange routing information dynamically.

The configuration process included:

- Enabling EIGRP using the same Autonomous System (AS) number on all routers.
- Advertising the directly connected networks.
- Establishing EIGRP neighbor relationships.
- Verifying dynamically learned routes.

## 5. Troubleshooting and Problem Solving

During the initial connectivity testing, I encountered ping failures between devices across the network.

Instead of changing configurations randomly, I followed a step-by-step troubleshooting approach.

### Problem Identified

- Initial ping tests were unsuccessful.
- Some router interfaces had incorrectly assigned IP addresses.
- Duplicate IP addresses were configured on different interfaces, causing IP addressing conflicts.

### Troubleshooting Steps

1. Tested connectivity using ping commands.
2. Checked individual router interfaces to identify where communication was failing.
3. Verified interface IP addresses using `show ip interface brief`.
4. Identified incorrectly assigned and duplicate IP addresses.
5. Corrected the IP addressing on the affected interfaces.
6. Repeated the ping tests to verify connectivity.

### Commands Used for Troubleshooting

```bash
show ip interface brief
show running-config
show ip route
ping <destination-ip>
```

This troubleshooting process helped me understand the importance of proper IP addressing and interface-level connectivity verification.

## 6. Verification and Connectivity Testing

After correcting the IP addressing issues and configuring EIGRP, the network was tested to verify routing and connectivity.

The following commands were used:

```bash
show ip eigrp neighbors
show ip route
show ip protocols
ping <destination-ip>
```

These commands help verify EIGRP neighbor relationships, dynamically learned routes, routing protocol information, and end-to-end connectivity.



## 7. Key Learnings

- Learned how to configure EIGRP on multiple routers.
- Understood how routers exchange routing information dynamically.
- Practiced verifying EIGRP neighbor relationships.
- Learned how to identify routing and IP addressing problems.
- Improved troubleshooting skills through interface-by-interface testing.
- Understood the importance of correct IP addressing for successful network communication.

## 8. Conclusion

This lab provided practical experience with EIGRP dynamic routing using three Cisco routers. I also learned how to troubleshoot connectivity issues by checking individual router interfaces and identifying duplicate IP addresses. Overall, this exercise improved my understanding of dynamic routing and network troubleshooting.

## Author 

Deen Md. Salauddin Kaif