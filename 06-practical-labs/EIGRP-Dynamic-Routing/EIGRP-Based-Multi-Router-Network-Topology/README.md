
##  Configuration of Multi-Router Network Using EIGRP Dynamic Routing Protocol

###  Introduction
In this lab, I designed and configured a multi-router network using Cisco Packet Tracer. The network consists of multiple routers, switches, and PCs connected through different LAN and WAN networks. The EIGRP (Enhanced Interior Gateway Routing Protocol) was used to establish dynamic routing and enable communication between different networks.

###  Lab Objectives
- To design a multi-router network topology using Cisco Packet Tracer.
- To configure IP addresses on router interfaces.
- To configure static IP addresses, subnet masks, and default gateways on PCs.
- To configure EIGRP as a dynamic routing protocol.
- To establish communication between different networks.
- To test network connectivity using the ping command.
- To identify and troubleshoot network configuration errors.

###  Configuration Procedure
First, I created the complete network topology in Cisco Packet Tracer using multiple routers, switches, and PCs. Then, I configured the IP addresses and subnet masks on the router interfaces and activated the interfaces using the `no shutdown` command.

After that, I configured the IP addresses, subnet masks, and default gateways on all PCs. Next, I configured the EIGRP dynamic routing protocol on the routers to exchange routing information and establish communication between different networks.

Finally, I tested the network connectivity using the ping command to verify whether all the connected networks could communicate successfully.

###  Topology 

![Multi Router Network Topology](Screenshots/EIGRP-Network-Topology.png)

###  Problems Faced and Troubleshooting

During the configuration process, I encountered some errors and solved them step by step.

**Problem 1: Incorrect IP Address Assignment**

While configuring Router-7, I mistakenly assigned the IP address intended for Router-2's FastEthernet0/2 interface to Router-7's FastEthernet0/0 interface. After identifying the mistake, I removed the incorrect IP address using the `no ip address` command and corrected the configuration.

**Problem 2: Ping Connectivity Failure**

After configuring all the routers and PCs, I tested the connectivity by sending a ping request from PC-A3 to PC-C3. However, the ping was unsuccessful.

**Problem 3: Missing IP Address on PC-C3**

To identify the problem, I checked the IP configuration of PC-C3 and discovered that no IP address had been assigned to it. I then configured the correct IP address, subnet mask, and default gateway on PC-C3.

**Problem 4: Successful Connectivity Test**

After correcting the missing IP configuration, I tested the connection again from PC-A3 to PC-C3 using the ping command. This time, the ping was successful, confirming that the connectivity problem had been resolved.

###  Testing and Verification
After completing all the configurations, I performed ping tests between different PCs to verify network connectivity. The successful ping response confirmed that the routers were properly configured and communication between the networks was established.

###  Conclusion
In conclusion, I successfully designed and configured a multi-router network using the EIGRP dynamic routing protocol in Cisco Packet Tracer. During this lab, I learned how to configure router interfaces, assign IP addresses to PCs, implement dynamic routing, and troubleshoot network connectivity problems. I also gained practical experience in identifying configuration errors and resolving them. Finally, successful ping tests confirmed that the network was functioning properly.

##  Author 

Deen Md. Salaudddin Kaif