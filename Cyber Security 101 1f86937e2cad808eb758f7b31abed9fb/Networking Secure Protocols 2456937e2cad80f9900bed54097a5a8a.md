# Networking Secure Protocols

Created: August 4, 2025 9:36 AM
How many times Reviewed: 1
Moved To Folder?: No
Select: Saturday
Subject: Networking

## Summary

In this section im going to learn about SSL/TLS and how to secure data going over the internet

## Notes

### TLS - Transport Layer Security

TLS is a cryptographic tool that is used to send secure and encrypted data across the clear net. TLS utilizes a 5 way handshake to establish trust and verify a connection. A server must get a CA (certificate authentication) to allow TLS to verify a website validity.   

**TLS Handshake**

| **Client Hello**  | Client sends a random number, the max version of TLS it supports, and a list of cipher suites it supports  |
| --- | --- |
| **Server Hello**  | Server responds with a random number of its own and a chosen cipher suite. Also sends certificate with its public key |
| **Key Exchange Client**  | Client sends encrypted message with the parameters aggreged on to make sure that  connection is secure |
| **Key Exchange Server** | Server does the same to ensure to tampering  |
| **Finished**  | Both sides confirm they’re ready, and encrypted communication begins. |

If any of the steps above fail the TLS connection will fail and a error message will be sent.

### HTTPS- Hypertext Transfer Protocol Secure

HTTPS uses HTTP and TLS to ensure a secure encrypted connection. 

After resolving the domain name HTTPS needs to do the following 3 steps.

1. Establish a TCP three-way handshake with the target server
2. Establish a TLS session
3. Communicate using the HTTP protocol; for example, issue HTTP requests, such as `GET / HTTP/1.1`

### Other Protocols with TLS

STMP, IMAP and POP3 all just add S to the end when using TLS to signify it is secure.

![image.png](Networking%20Secure%20Protocols%202456937e2cad80f9900bed54097a5a8a/image.png)

This is a example of the default ports used for secure and insecure traffic.

### SSH

SSH and OpenSSH offer secure connection and establishes a secure tunnel for data to be sent. 

It protects against Man in The Middle attacks by notifying on any key adds. 

**SFTP -SSH File Transfer Protocol.**

This is what SSH uses to securly transfer protocols over it. You can turn this on by setting it up in SSH configuration. 

**This differes from FTPS.**

- FTPS is the secure version of FTP but unlike SFTP it needs a TLS certificate to work properly which takes much more set up.

### Test

1. What is the purpose of TLS?
2. What does the client send during the Client Hello step?
3. What does the server send during the Server Hello step?
4. What is the purpose of the Key Exchange steps?
5. What happens if one of the handshake steps fails?
6. What is the difference between HTTP and HTTPS?
7. What are the 3 steps HTTPS performs after resolving a domain name?
8. What are cipher suites?
9. What is a CA and what is its purpose in TLS?
10. Name two protocols that use TLS and how their names change when secured.
11. What port does HTTPS usually use?
12. What is the difference between SFTP and FTPS?
13. Which protocol does SFTP run over?
14. How does SSH protect against Man-in-the-Middle attacks?
15. What is the role of OpenSSH?