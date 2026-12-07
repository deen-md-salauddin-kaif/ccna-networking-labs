## Overview

This practical lab demonstrates how to configure **Static Routing between four different LANs using two Cisco 1841 routers** in Cisco Packet Tracer.

First, I created four separate LANs using four switches and eight PCs. Each router connects to two LANs through its interfaces. Router0 connects to LAN A (`172.20.10.0/24`) and LAN B (`110.100.100.0/24`), while Router3 connects to LAN C (`175.10.10.0/24`) and LAN D (`195.168.15.0/24`).

Next, I connected both routers using a point-to-point network (`192.168.10.0/24`) and assigned IP addresses to their connected interfaces. I configured the IP addresses and default gateways on all PCs.

Finally, I configured static routes on both routers using the next-hop IP address so that each router could reach the remote LANs. I used ping commands to verify connectivity between devices across all four LANs.

Through this lab, I gained practical experience with multi-LAN network design, router interface configuration, IP addressing, static routing, and network connectivity testing.