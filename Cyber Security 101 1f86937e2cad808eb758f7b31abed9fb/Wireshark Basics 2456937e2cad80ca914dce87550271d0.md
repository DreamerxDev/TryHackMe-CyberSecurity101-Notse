# Wireshark Basics

Created: August 4, 2025 2:36 PM
How many times Reviewed: 0
Moved To Folder?: No
Select: Tuesday
Subject: Admin

## Summary

Wireshark is a tool that can track inbound and outboud packets on a device. This will be important to know for my home lab and CCNA.

## Note

### Wireshark Overview

**Color Packets -** 

In **`View —> View Colorized Packet`** You can see and edit how packets are colored.

**Managing PCAP files -**

You can merge PCAP files by going to **`file —> “merge”`** then selecting the two file you want to merge. This can be helpful in keeping something you are looking at in one place.

**View File Details -**

You can view the file details like the SHA256 key or things like the date the packets were captured. This is pretty helpful in making sure you are looking through the right things.

**`Statistics —> Capture File Properties`**

**Viewing packet details**

In the details pane (bottom left) you can view the packet details and see information of the packet based on the OSI model being used. You can view things like..

- When the packet was recived
- how large the payload is
- TCP or UDP
- and much much more.

### Navigating Wireshark

`Ctrl + E` - Find specific text in packet. Can change case sensitivity, 

`Ctrl + G` - Jump to packet number 

`Right click on packet --> mark packet` - You can do this to mark specific packets

Under file you can export specific packets to filter out the noise. You can also export objects (files) to help diagnose problems.

### Packet Filtering

You can filter packets tons of ways learn more about this later.

### Test

1. What menu path lets you colorize packets in Wireshark?
2. How do you merge two PCAP files together?
3. Where can you find metadata like SHA256 hash and capture date of a PCAP file?
4. What keyboard shortcut lets you search for specific text in packets?
5. What shortcut jumps you to a specific packet number?
6. How can you highlight or mark a packet manually?
7. Name two things you can view in the details pane of a packet.
8. Why might you export specific packets from a capture?
9. What can you export besides packets that may help diagnose a problem?
10. What protocol-related info can be viewed in the packet detail pane (e.g. TCP vs ____)?