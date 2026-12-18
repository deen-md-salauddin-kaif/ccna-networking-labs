# Single Area OSPF Routing Configuration

## Overview
This practical demonstrates the configuration of Single Area OSPF (Open Shortest Path First) routing using Cisco Packet Tracer.

The network consists of two routers, four switches, eight PCs, and two laptops. Both routers are configured with OSPF in Area 0 to enable dynamic routing between different networks.

## Network Topology
- 2 Cisco 1841 Routers
- 4 Cisco 2960 Switches
- 8 PCs
- 2 Laptops

![Network Topology](Screenshots/Network-Topology.png)

## Technologies Used
- Cisco Packet Tracer
- OSPF Dynamic Routing
- IPv4 Addressing
- Cisco IOS CLI

## Configuration

### 1. Router Interface Configuration
Configured IP addresses on the router interfaces and enabled them using the `no shutdown` command.

### 2. OSPF Configuration on Router 1

```bash
router ospf 100
network 10.0.0.0 0.255.255.255 area 0
network 172.168.0.0 0.0.255.255 area 0
network 195.168.10.0 0.0.0.255 area 0
```

### 3. OSPF Configuration on Router 2

```bash
router ospf 200
network 192.168.10.0 0.0.0.255 area 0
network 192.168.20.0 0.0.0.255 area 0
network 172.168.0.0 0.0.255.255 area 0
```

## Verification Commands

```bash
show ip route
show ip ospf neighbor
show ip protocols
```

## Key Topics
- Single Area OSPF
- OSPF Area 0
- Dynamic Routing
- Router Interface Configuration
- Network Advertisement
- Routing Table Verification

## Conclusion

In this practical, Single Area OSPF routing was configured successfully using Cisco Packet Tracer. Two routers were configured with OSPF in Area 0 to exchange routing information dynamically. This practical helped develop a better understanding of OSPF configuration, IP addressing, network advertisement, and dynamic routing between different networks.