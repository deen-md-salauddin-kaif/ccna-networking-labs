
# Multi-Branch Enterprise Network Using Static Routing

## Overview

This repository contains my networking practice using Cisco Packet Tracer. I have designed a multi-branch network topology and practiced configuring static routing between different networks.

The main purpose of this practice is to understand how routers communicate with each other and how static routes are used to establish communication between multiple LAN networks.

## Tools and Technologies

- Cisco Packet Tracer
- Static Routing
- IP Addressing
- Subnet Mask
- Router Configuration
- LAN and WAN Networking

## Network Topology

The topology consists of:

- 1 Central Router (Router-1)
- 4 Branch Routers (Router-2, Router-3, Router-4, Router-5)
- Multiple Switches
- PCs and Laptops
- WAN connections between routers

## IP Addressing

### LAN Networks

| Router | Network Address | Default Gateway |
|---|---|---|
| Router-5 | 192.168.10.0/24 | 192.168.10.1 |
| Router-4 | 192.168.20.0/24 | 192.168.20.1 |
| Router-2 | 192.168.30.0/24 | 192.168.30.1 |
| Router-3 | 192.168.40.0/24 | 192.168.40.1 |

Subnet Mask: `255.255.255.0`

## WAN IP Addressing

| Connection | Central Router IP | Branch Router IP |
|---|---|---|
| Router-1 ↔ Router-5 | 150.200.50.1 | 150.200.50.2 |
| Router-1 ↔ Router-4 | 150.100.50.1 | 150.100.50.2 |
| Router-1 ↔ Router-2 | 150.150.50.1 | 150.150.50.2 |
| Router-1 ↔ Router-3 | 150.250.50.1 | 150.250.50.2 |

## Static Routing Configuration

### Router-5

```cisco
enable
configure terminal
ip route 192.168.20.0 255.255.255.0 150.200.50.2
ip route 192.168.30.0 255.255.255.0 150.200.50.2
ip route 192.168.40.0 255.255.255.0 150.200.50.2
end
write memory
```

### Router-4

```cisco
enable
configure terminal
ip route 192.168.10.0 255.255.255.0 150.100.50.1
ip route 192.168.30.0 255.255.255.0 150.100.50.1
ip route 192.168.40.0 255.255.255.0 150.100.50.1
end
write memory
```

### Router-2

```cisco
enable
configure terminal
ip route 192.168.10.0 255.255.255.0 150.150.50.1
ip route 192.168.20.0 255.255.255.0 150.150.50.1
ip route 192.168.40.0 255.255.255.0 150.150.50.1
end
write memory
```

### Router-3

```cisco
enable
configure terminal
ip route 192.168.10.0 255.255.255.0 150.250.50.1
ip route 192.168.20.0 255.255.255.0 150.250.50.1
ip route 192.168.30.0 255.255.255.0 150.250.50.1
end
write memory
```

### Router-1 (Central Router)

```cisco
enable
configure terminal
ip route 192.168.10.0 255.255.255.0 150.200.50.2
ip route 192.168.20.0 255.255.255.0 150.100.50.2
ip route 192.168.30.0 255.255.255.0 150.150.50.2
ip route 192.168.40.0 255.255.255.0 150.250.50.2
end
write memory
```

## Verification Commands

Check router interface status:

```cisco
show ip interface brief
```

Check the routing table:

```cisco
show ip route
```

Check router configuration:

```cisco
show running-config
```

## Connectivity Testing

The `ping` command is used to test connectivity between devices in different LAN networks.

Example:

```bash
ping 192.168.20.2
ping 192.168.30.2
ping 192.168.40.2
```

## Learning Outcomes

Through this networking practice, I learned:

- How to design a multi-branch network topology.
- How to configure IP addresses on routers.
- How to configure static routes.
- How to use next-hop IP addresses.
- How to configure default gateways on PCs.
- How to verify network connectivity using ping.
- How to troubleshoot basic routing problems.

## Conclusion

This practice helped me understand the fundamentals of static routing and communication between multiple LAN networks using Cisco Packet Tracer.

I will continue practicing different networking concepts to improve my knowledge and practical skills.

---
