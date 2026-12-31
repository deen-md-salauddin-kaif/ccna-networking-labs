# Multi Router Static Routing with DNS

## 1. Introduction

In this practical lab, I configured a multi-router network using Cisco Packet Tracer. I used Static Routing to establish communication between different networks and configured a DNS Server to resolve hostnames into IP addresses.

The network contains five routers, multiple switches, end devices, and one dedicated DNS Server.

## 2. What is DNS?

**DNS (Domain Name System)** is a service that translates human-readable hostnames or domain names into IP addresses.

Computers communicate with each other using IP addresses. However, remembering multiple IP addresses can be difficult. DNS makes communication easier by allowing users to access devices using names instead of remembering their IP addresses.

**Example:**

Instead of using an IP address:

```text
192.168.30.11
```

We can use a hostname:

```text
finance-1
```

The DNS server resolves the hostname into its corresponding IP address.

## 3. Network Topology

I created the network topology using Cisco Packet Tracer.

The network includes:

- 4 Routers
- Multiple Switches
- Finance Department PCs
- Guest Department PCs
- Library PCs
- Atif and Kaif PCs
- 1 DNS Server

Different network segments are connected through routers to allow communication between them.

## 4. IP Address Configuration

First, I configured IP addresses on the router interfaces and end devices.

I assigned different IP networks to different departments and router-to-router connections.

After configuring the IP addresses, I used the following command to verify the interface configuration:

```bash
show ip interface brief
```

This command displays the interface names, assigned IP addresses, and interface status.

## 5. Static Routing Configuration

After completing the IP address configuration, I configured Static Routing on all five routers.

Static Routing allows a router to reach remote networks by manually specifying the destination network and next-hop IP address.

**Command Syntax:**

```bash
ip route destination-network subnet-mask next-hop-ip
```

I configured the required static routes on each router so that different networks could communicate with each other.

To verify the routing table, I used:

```bash
show ip route
```

This command displays the routing table, including directly connected and static routes.

## 6. DNS Server Configuration

After configuring the network and static routes, I configured the DNS Server.

**Configuration Steps:**

1. Open the DNS Server.
2. Go to the **Services** tab.
3. Select **DNS**.
4. Turn the DNS service **ON**.
5. Enter a hostname in the Name field.
6. Select **A Record** as the record type.
7. Enter the corresponding IP address.
8. Click **Add** to save the DNS record.

### DNS Records

I added the following DNS A Records:

| Hostname | IP Address |
|---|---|
| atif | 192.168.10.11 |
| dns-server | 192.168.10.100 |
| finance-1 | 192.168.30.11 |
| finance-2 | 192.168.30.12 |
| guest-1 | 200.168.30.11 |
| guest-2 | 200.168.30.12 |
| kaif | 192.168.10.12 |
| library-1 | 10.10.10.11 |
| library-2 | 10.10.10.12 |

**Important:** Each end device must be configured with the DNS Server IP address (`192.168.10.100`) so that it can use the DNS service.

## 7. Connectivity Testing (Ping)

After configuring IP addresses and Static Routing, I tested connectivity between different networks using the `ping` command.

**Command:**

```bash
ping <destination-IP>
```

Initially, I could not get successful ping replies between the networks. After troubleshooting and correcting the configuration errors, I performed the ping tests again and successfully received replies.

## 8. Troubleshooting

While configuring Static Routing, I faced a connectivity problem. Even after configuring static routes, I was not receiving successful ping replies between different networks.

To identify the problem, I checked the IP configurations and routing tables of all routers.

**Commands used:**

**1. Check IP Interface Configuration**

```bash
show ip interface brief
```

I used this command to check the IP addresses assigned to router interfaces and verify their status.

**2. Check Routing Table**

```bash
show ip route
```

I used this command to check the routing tables and verify whether the required static routes were available.

During troubleshooting, I found that some IP addresses were incorrectly configured. I corrected those IP addresses and checked the routing configurations again.

After fixing the errors, I tested the connectivity using the `ping` command and successfully received ping replies.

This process helped me understand how important correct IP addressing and routing configurations are for communication between different networks.

## 9. Commands Used

| Command | Purpose |
|---|---|
| `show ip interface brief` | Check interface IP addresses and status |
| `show ip route` | View the routing table |
| `ip route` | Configure static routes |
| `ping` | Test network connectivity |

## 10. Learning Outcomes

Through this practical lab, I learned:

- How to configure IP addresses on router interfaces.
- How to configure Static Routing on multiple routers.
- How to configure a DNS Server in Cisco Packet Tracer.
- How to create DNS A Records.
- How DNS resolves hostnames into IP addresses.
- How to verify routing tables and interface configurations.
- How to troubleshoot IP addressing and routing problems.
- How to test connectivity between different networks.

## 11. Conclusion

This lab helped me gain practical experience in multi-router network configuration, Static Routing, and DNS services. I also improved my troubleshooting skills by identifying and correcting IP addressing errors and verifying routing tables.

Successfully completing the ping tests helped me understand how different networks communicate through static routes.
