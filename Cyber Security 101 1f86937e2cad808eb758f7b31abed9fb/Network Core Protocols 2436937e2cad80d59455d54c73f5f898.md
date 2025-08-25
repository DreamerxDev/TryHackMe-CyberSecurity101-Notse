# Network Core Protocols

Created: August 2, 2025 12:20 PM
How many times Reviewed: 2
Moved To Folder?: No
Select: Saturday
Subject: Networking

**Networking Core Protocols**

## Summary

This section we are going to learn about 

- WHOIS
- DNS
- HTTP and FTP
- SMTP, POP3, and IMAP

## Why

Further knoweldge on network protocols 

## Notes

### More about DNS

**DNS operates on layer seven of the OSI model (the application layer). DNS properly maps domain names to the right IP addreeses.** 

- **DNS traffic usually uses UDP port 53 by default and TCP port 53 as a backup.**

**The four main types of DNS records**  

| Record Name | Function | Example  |
| --- | --- | --- |
| **A Record** | This record maps one or more host names to a IPv4 address  | [`example.com](http://example.com) —> 127.0.0.1` |
| **AAAA Record** | This record works the same as `A Record`  but uses IPv6 addresses  |  |
| **Cname Record** | Maps a domain name to another domain name. | [`www.example.com](http://www.example.com), example.com, example.org` All lead to same domain. |
| **MX Record**  | Responsilbe for dealing with email to a domain. MX = Mail Exchange. |  |

### whois command

`whois "example.com"` - this can be used to look at tons of information about the DNS and its creator. It will show things like when it was created, who made it, contact info, etc.. You can hide this information but it is still a good tool to look at info on a DNS.

### HTTP and HTTPS

HTTPS is the secure version of HTTP both of which rely on TCP to work. These also define how your web browser commuicates with web services.

HTTP commonly used port —> port:80

HTTPS commonly used port —> port:443

**4 main types of communication with web services**

| Type  | Output |
| --- | --- |
| **GET** | Retrives data from a server, like files or images  |
| **POST** | Allows user to submit data to the server |
| **PUT**  | Used to create a new resource on a server |
| **DELETE** | Deletes a specfic file. |

### FTP - File Transfer Protocol

FTP is the protocol responsible for transferring files. It is much more efficient at this than HTTP.

FTP Listening port is usually —→ port:21

use `ftp 127.0.0.1` to connect

**Example commands defined by the FTP protocol are**

| USER | This is used to input user name  |
| --- | --- |
| PASS | This is used to input password |
| RETR | Download a file from the server to the clients directory |
| STOR | upload a file from a client to a server |

**Useful to know**

You can do `ls` to list out directories on the website and do `type ascii` to change it to human readable text.

### SMTP - Simple mail transfer protocol

SMTP is the protocol responsible for sending email to the correct mail server.
It works with the DNS protocol — specifically the MX record — to ensure emails are routed to the right destination.

**SMTP listens on port 25**

**Sending email securly from a client —> port:587**

`Use telnet + server + port` to connect

Commands used by mail client

- `HELO` or `EHLO` initiates an SMTP session
- `MAIL FROM` specifies the sender’s email address
- `RCPT TO` specifies the recipient’s email address
- `DATA` indicates that the client will begin sending the content of the email message
- `.` is sent on a line by itself to indicate the end of the email message

### POP3

POP3 lets you take a SMTP and download it to read it in your email. this protocol deletes the message from the server once it is received.

**POP3 listening port —> port:110 (TCP)**

How to access

- `telnet 127.0.0.1 110`
    - AUTH
    - USER
    - PASS

Commands used to commmunicate with POP3.

- `USER <username>` identifies the user
- `PASS <password>` provides the user’s password
- `STAT` requests the number of messages and total size
- `LIST` lists all messages and their sizes
- `RETR <message_number>` retrieves the specified message
- `DELE <message_number>` marks a message for deletion
- `QUIT` ends the POP3 session applying changes, such as deletions

### IMAP - Internet Message Access Protocol

**IMAP** allows us to check our emails on different devices **without downloading or deleting them**, unless we choose to. It’s the most commonly used protocol today because of its ability to **sync messages across multiple devices in real time**.

IMAP listens —> port:143

or 993 for secure

Commands you can use for IMAP

- `LOGIN <username> <password>` authenticates the user
- `SELECT <mailbox>` selects the mailbox folder to work with
- `FETCH <mail_number> <data_item_name>` Example `fetch 3 body[]` to fetch message number 3, header and body.
- `MOVE <sequence_set> <mailbox>` moves the specified messages to another mailbox
- `COPY <sequence_set> <data_item_name>` copies the specified messages to another mailbox
- `LOGOUT` logs out

### Important Ports to Remember

![image.png](Network%20Core%20Protocols%202436937e2cad80d59455d54c73f5f898/image.png)

### Test

- What port does DNS use by default?
- What DNS record type handles email delivery?
- What port does HTTPS use?
- What protocol is used to send email?
- Which port is used to send email securely from a client?
- Which protocol downloads and deletes email from the server?
- Which protocol lets you sync email across multiple devices?
- What port does FTP usually use?
- What does the `RETR` command do in FTP?
- What's the difference between POP3 and IMAP in one sentence?