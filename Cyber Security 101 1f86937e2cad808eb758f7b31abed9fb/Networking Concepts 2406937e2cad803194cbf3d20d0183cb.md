# Networking Concepts

Created: July 30, 2025 1:41 PM
How many times Reviewed: 3
Moved To Folder?: No
Select: Tuesday
Subject: Networking

## Summary

This will go over basic networking concepts and teach me the fundementals I need to grow.

## Why

This is increadbly important for my CCNA cert and just overall knowledge of networking.

## Notes

### The OSI model

**Layer 1 : Physcial layer** 

- This layer is the physical connection used to establish a internet connection. Think ethernet cable, fiber optic cable, wifi. Data transmission can be via an electrical, optical, or wireless signal.

**Layer 2 - Data Link Layer**

- Data layer is resposible for sending information to devices on the same network. Uses MAC addresses to help with communication.
    - `MAC ADDRESS` - This is the physcial address of a device that helps identify it on this layer. The first half of the address signifies who made the device and the latter half is the uniqe identifer.

**Layer 3 - Network Layer**

- This layer focuses on sending data between two networks and finding the most optimal path to send packets through.

**Layer 4 - Transport Layer** 

- Supports and establishes end to end connection between running applications on different hosts. This is where TCP and UDP come into play.

**Layer 5 - Session Layer**

- Responsible for establishing, maintaining , and synchronizing communication between applications.
    - Establishing means initating a connection and deciding what peramters are needed to do so. And syncronizing communication ensures data is sent in the correct order and all together while also have protocols to deal with errors in the processes.

**Layer 6 - Presentaiton layer**

- The presentation layer ensures the data is delivered in a form the application layer can understand. Layer 6 handles data encoding, compression, and encryption.

**Layer 7 - Application Layer** 

- The application layer provides network services directly to end-user applications. Your web browser would use the `HTTP` protocol to request a file, submit a form, or upload a file.

### TCP/IP Model

This model is the Transmition Control Protocol/Internet Protocol. This model was made by DoD and can still work even if some parts are offline. This model unlike the OSI is grouped into 5 parts.

| Layer |                               Description  |
| --- | --- |
| **Layer 1- Physical layer**  | **same as OSI** |
| **Layer 2 - Link layer** | **same as OSI** |
| **Layer 3 - Internet layer**  | **same as Netowork layer in OSI** |
| **Layer 4 - Transport layer** | same as OSI |
| **Layer - 5 Application layer** | Groups Layers 5, 6 ,7 all together from the OSI so this is the `session layer`, `presentation layer` , and `application layer` from the OSI all in one. |

### IP address and Subnetting

**Subnetting - Subnetting** is the process of dividing a **large network (IP block)** into **smaller, more manageable pieces** called **subnets**.
**Research this more!!** 

**IP Address -** Is an identifier that is assigned to a device on a network. Helps signiy who the device is and where it is on the network. 

- in a ip address “0” is reserved for the network address and “255” is reserved for the brodcast address.
    - If the brodcast adress is pinged it targets everything on the network.
- IPv4 is the stanard IP address
    - Made of of 32 bits and 4 octets
- IPv6 non standard

**Private vs Public IP**

**Private** - These IP addresses cannot send or receive non local data. They need to communicate with a public IP that supports (NAT) on the network to access the internet. 

List of what are private IP’s

| **From** | **To** |
| --- | --- |
| 10.0.0.0 | 10.255.255.255 |
| 172.16.0.0 | 172.31.255.255 |
| 192.168.0.0 | 192.168.255.255 |

**Public** - Public IP’s are used to communcate with the outside world.

### Routing

Routing is the term for how packets are moved across the internet. When you send a packet out routing will decide the best way to reach your end point. Often jumping from multiple points before reaching a destination.

### UDP vs TCP

**UDP - User Datagram Protocol**

- Operates on layer 4 of the OSI
- Connectionless protcol that does not have a way of knowing if a packet was recevied correctly.
- Uses ports as a way to send data. Prots ranging from 1-65535.
- This mode is faster than its TCP counter part but much less reliable. Used for things that dont always need all data to still funtion.

**TCP - Transmiton Control Protocol**

- Operates on layer 4 of the OSI
- Uses a 3 way handshake to establish a connection with the server. It uses SYN and ACK to confirm the handshake. Goes like this…
    
    ![image.png](Networking%20Concepts%202406937e2cad803194cbf3d20d0183cb/image.png)
    

### Encapsulation

Encapsulation is the process of wraping up a data to be sent over the wire. This happens anytime you send data online.

Whenever you perform an action the data goes down the OSI model starting from the appliation layer. Each layer adds a header and continues down doing the same process. When it reaches the final layer (the physical layer) it packs all the headers to bits.

**What each header adds to the escapsulation**

| Layer | Adds |
| --- | --- |
| Application | Segment / Datagram |
| Transport  | Packet / Perfroms 3 way handshake |
| Network | Frame / encapsulates IP |
| Data Link | Bits /  |
| Physical Layer | Breaks it all down and checks ip to find right destination. |

### telnet

This command lets up conenct to a remote terminal through a port. Use `telnet "ip address" "port number"`

### Test

1. What are the 7 layers of the OSI model, in order from Layer 1 to Layer 7?
2. What does the Data Link Layer (Layer 2) use to identify devices on a local network? What are the two parts of this identifier?
3. What is the main function of the Transport Layer, and which two protocols work at this layer?
4. Which OSI layers are merged into a single layer in the TCP/IP model, and what is that layer called?
5. What is the purpose of subnetting, and what does it help accomplish within a network?
6. What are the three ranges of private IPv4 addresses? (Give the from → to for each block)
7. What is the difference between TCP and UDP in terms of reliability and connection?
8. Describe the process of encapsulation. What does each OSI layer add to the data as it moves down the stack?
9. What happens when you ping the broadcast address of a network (e.g. .255)? What is this used for?
10. What is the telnet command used for, and what is the syntax to use it?