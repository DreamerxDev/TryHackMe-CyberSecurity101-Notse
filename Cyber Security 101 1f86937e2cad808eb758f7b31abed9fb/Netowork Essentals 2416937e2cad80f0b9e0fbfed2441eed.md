# Netowork Essentals

Created: July 31, 2025 4:06 PM
How many times Reviewed: 2
Moved To Folder?: No
Select: Tuesday
Subject: Networking

## Summary

Foundational knowledge into how networking works. Will learn about things like DHCP.

## Why

Increadbly important for my CCNA knowledge and overall knoweledge needed to become a cloud sec engineer.

## Notes

### **DHCP - Dynamic Host Configuration Protocol**

*DHCP is used to automatically asign a IP addresses and other network configuration settings to a device. Usually done on a local or private network.*

**For a device to connect to the internet it expects a few things**

- IP address along with subnet mask
- Router (or gateway)
- DNS server

**DHCP used 4 steps to establish a conntection. (acronym DORA).**

- **`DHCP Discover`** - looks for a DHCP server to connect to
- **`DHCP Offer`** - Offers a IP address to the client
- **`DHCP Request**` - Acknowleges IP offered and accepts
- **`DHCP Acknowledge`** - Server responds confirming that the IP now belongs to the client.

**By the end DHCP you should have the following.**

- Leased IP given to you by the Server
- The gateway to route all your outbound traffic
- A DNS server to resvole domain names.

### ARP - Address Resolution Protocol

**ARP (Address Resolution Protocol)** is the protocol that lets a device find out the **MAC address** of another device on the **same local network**, given its **IP address**.

***Important note***

Devices dont usally need to know other MAC addresses while sending and reciving data. The only time they do need to know MAC addresses is when two devices on the same network are communicating with each other.

### Ping and Tracert

`ping` - this command sends out a ICMP request to a server and waits for a reply. Checks if you can connect to a certain service.

`tracert` - this command uses a ICMP message to trace its route to the given server. This command is used to track and see how your connection travels and reaches a target.

### Rounting

**Types of algorithims for routing** 

| **Type** | **How it works**  |
| --- | --- |
| **OSPF (Open Shortest Path First)** | OSPF allows routers to talk to each other and map out the entire network. OSPF uses this to find the quickest path avalible. |
| **EIGRP (Enhanced Interior Gateway Routing Protocol)** | This is a cisco proprietary protocol. It allows routers to share inforamtion with each other to find all possible routes it can take. It takes those routes and determines cost and speed then picks best. |
| **BGP (Border Gateway Protocol)** | This is most the most common protocol for using the interent. It allows different ISP devices to communicate with each other. |
| **RIP (Routing Information Protocol)** | Used on smaller networks. Takes info on number of routers and maps out the hops to communicate with them. |

### NAT - Network Address Transtalton

NAT is used to **conserve IPv4 addresses** by letting **many private IPs** share **one public IP** to access the internet. The router manages this translation behind the scenes.

### **How it works:**

1. Your private device (e.g., 192.168.1.5) sends traffic to the internet.
2. The router **replaces your private IP with its public IP** (NAT).
3. It keeps track of which private device made which request.
4. When the reply comes back, the router **sends it to the correct private IP**.

![image.png](Netowork%20Essentals%202416937e2cad80f0b9e0fbfed2441eed/image.png)

### Test

**1.** What does DHCP stand for, and what is its purpose?

**2.** List the 4 steps of the DHCP process in order and explain what each does.

**3.** What three pieces of info does a device typically get from a DHCP server?

**4.** What protocol helps a device find the MAC address of another device on the same network?

**5.** Do devices always need to know MAC addresses to communicate? Explain.

**6.** What does the `ping` command do, and what protocol does it use?

**7.** What does `tracert` do differently from `ping`?

**8.** Which routing protocol is Cisco-proprietary and finds multiple paths, then picks the best one?

**9.** Which routing protocol is typically used between ISPs on the internet?

**10.** What is NAT, and why is it important for IPv4 networks?