# Routing

# Network Topologies

A network can be design in diferent forms, each form have their advantages and disvantages:
     
- Bus Topology: Simple layout and cheap but vulnerable to failure and only suitable for low traffic volumes. Not used for office networks today, but can still be found within some consumer products.
- Ring Topology: Easy to manage and with a low risk of collision but reliant on all nodes being powered up and in full working order. Rarely used today.
- Star Topology: All devices are connected to a central switch, which makes it easy to add new nodes without rebooting all currently connected devices. This topology makes efficient use of cable and is easy to administer. On the other hand, the health of the switch is vital. This topology requires monitoring and maintenance. However, it is a commonly encountered topology. 
 Mesh
- Mesh Topology Each node is connected to every other mode with a direct link. This topology creates a very reliable network, but requires a large amount of cable and is difficult to administer. Wifi networks make this topology more feasible.
- Hybrid Topology Combines two or more of the standard topologies. This can be a good solution to create quickly link together different existing networks into a unified system. Don’t confuse the term “hybrid network topology” with “hybrid system” – a term that is applied to the combination of onsite and cloud resources.

# Routing
Every router in a network have routes to send the packets, this routes can be for adjacent networks or for distant networks. Exists protocols and mechanisms to allow the routers to learn this routes. Some of the commons ones are
- OSPF
- RIP
- BGP
This type of protocols are called Dynamic Routing and can be divided in two types of protocols:
-Distance Vector
-Link State Routing


# Network Switching 
A switch have a important role in LAN networks, in today networks the switch can deliver PoE to APs or other devices, can have ARP guard to avoid the floading of fake MAC address to the ARP Table and other features importants to deliver a good networks in LANs environments

# Things I want to know more about

- Know more about OSPF all the details about the protocol.
