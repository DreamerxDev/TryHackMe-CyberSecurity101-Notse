# Nmap the basics

Created: August 6, 2025 10:51 AM
How many times Reviewed: 0
Moved To Folder?: No
Select: Thrusday
Subject: Networking

## Summary

Nmap is a tool used to scan networks for running services or active hosts. This is a powerful tool that saves tons of times when digging into networks.

## Notes

### Discovering Who Is Online

Specifying targets using nmap

| `-` | using ‘-’ you can list a range of IP’s you want to look at.  |
| --- | --- |
| `/` | this is used to scan a subnet like 192.168.0.1/24 |
| `'hostname'` | typing a host name will scan that domain with nmap |

Useful Flags For Host Discovery

- `-sn` : this means “ping scan” it only checks for what hosts are responding and does not check for open ports or anything.
- `-sL`: this will show a list of hosts that it will scan with out actually scanning them. Good to ensure you are scanning the right things.
- `-sn`: this will attemps to discover hosts without trying to find out much about the services running on them. This causes less noise.

### Finding Out Who is Listening

nmap lets you see which ports are actively listening. You can search for specifcly TCP or UDP connections. 

**Useful flags for listening**

| `-sT` | this will try and establish a connection via TCP then tear the connection down. |
| --- | --- |
| `-sU` | this will establish UDP connections by using ICMP packets. |
| `-sS` | this will perform a “stealthy” scan with TCP. It will send a tcp-syn packet and listen for a response. It will kill the connection before it is fully done. |

**Flags for specifying ranges** 

***By default nmap scans the 1000 most common ports.***

| `-F` | this will scan the 100 most common ports. |
| --- | --- |
| `-p’range’` | this will scan the specified range. like -p10-1000 will scan port 10 through 1000 |
| `-p-` | this scans all ports. |

### Version Detection

**Flags for version detection** 

| `-sV` | this scans for services and versions on a port |
| --- | --- |
| `-O` | Scans for OS version. Not completely accurate but gives a good range. |
| `-A` | This scans for services, versions, OS, and more add ons. very good allrounder. |
| `-Pn` | scans for closed ports as well. |

### Controlling Speed

namp has flags that help control the speed in which it scans for ports. You can add these flags to seems less suspious and avoid detection from security features.

| `-T0` |  paranoid |
| --- | --- |
| `-T1`  | sneaky |
| `-T2`  | polite |
| `-T3`  | normal |
| `-T4`   | aggressive |
| `-T5`  | insane |

### Controlling What You See

| `-v` | adding this flag shows what namp is doing live. great for tasks that take a long time. |
| --- | --- |
| `-oN <filename>`  | this will save the output in normal output to the folder you type. |
| `-oX <filename>` | this will save it in XML format to the file you type |
| `-oG <filename>` | saves it in a file that can be grep’d |
| `-oA <filename>` | saves output in formats above with specificed file name. |

### Test

1. What does the `sn` flag do in an Nmap scan, and why might you use it?
2. What’s the difference between using `sT` and `sS` in Nmap?
3. What flag shows you a list of hosts that *would* be scanned, without actually scanning them?
4. What does the `/24` in an address like `192.168.0.1/24` tell Nmap to do?
5. How would you tell Nmap to scan **all** ports instead of the default 1000?
6. What does the `sV` flag do, and when would it be useful?
7. What is the most aggressive Nmap timing option, and what’s the safest (quietest)?
8. If you want to save output that can be used with `grep`, which flag do you use?
9. What does the `A` flag do, and why is it powerful?
10. What’s the difference between `F` and `p-` in terms of port scanning?