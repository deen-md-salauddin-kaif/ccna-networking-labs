# Multi-Router-Network-Topology-Using-RIP-Routing-Protocol(RIPV1)

## Lab Overview

In this lab, I configured **RIP Version 1 (RIPv1)** in Cisco Packet Tracer to enable dynamic routing between multiple networks.

The topology consists of five routers, four switches, twelve PCs, and four laptops. A central router connects four other routers, and each router provides connectivity to a separate LAN.

RIPv1 allows routers to exchange routing information dynamically and learn routes to remote networks.

## Lab Objectives

- Understand the fundamentals of Dynamic Routing.
- Configure RIP Version 1 (RIPv1) on multiple routers.
- Configure IP addresses on router interfaces.
- Establish communication between multiple LANs.
- Understand how routers exchange routing information.
- Verify routing tables and network connectivity.

## Network Topology

![RIP Dynamic Routing Topology](Screenshots/Network-Topology.png)

## Network Devices Used

| Device | Quantity |
|---|---:|
| Cisco 1841 Routers | 5 |
| Cisco 2960 Switches | 4 |
| PCs | 12 |
| Laptops | 4 |

## IP Addressing Scheme

### LAN Networks

| Router | LAN Gateway IP |
|---|---|
| Router 1 | 192.168.10.1 |
| Router 2 | 192.168.20.1 |
| Router 3 | 192.168.30.1 |
| Router 4 | 192.168.40.1 |

### Router-to-Router Connections

| Connection | IP Addresses |
|---|---|
| Router 1 ↔ Central Router | 172.16.18.2 ↔ 172.16.18.1 |
| Router 2 ↔ Central Router | 10.10.50.2 ↔ 10.10.50.1 |
| Router 3 ↔ Central Router | 130.168.10.2 ↔ 130.168.10.1 |
| Router 4 ↔ Central Router | 110.10.100.2 ↔ 110.10.100.1 |

## RIP Version 1 Configuration

RIP Version 1 was configured on the routers to exchange routing information dynamically.

Basic Cisco IOS configuration commands:

```bash
enable
configure terminal
router rip
network <network-address>
```

The appropriate network statements were configured according to the directly connected networks of each router.

**Note:** RIPv1 is a classful routing protocol. It does not include subnet mask information in its routing updates and does not support VLSM.

## Verification Commands

The following commands were used to verify router interfaces, routing information, and RIP configuration.

**Check interface status:**

```bash
show ip interface brief
```

**Check routing table:**

```bash
show ip route
```

**Check RIP protocol information:**

```bash
show ip protocols
```

**Check running configuration:**

```bash
show running-config
```

## Connectivity Testing

Use the `ping` command to test connectivity between devices on different networks.

```bash
ping <destination-ip>
```

## Lab Outcomes

Through this practical lab, I learned:

- How to configure RIP Version 1 on multiple routers.
- How dynamic routing works between different networks.
- How routers exchange routing information.
- How to verify learned routes using the routing table.
- How to test network connectivity using the ping command.

## Tools Used

- Cisco Packet Tracer
- Cisco IOS CLI

---

**Author:** Deen Md. Salauddin Kaif  
