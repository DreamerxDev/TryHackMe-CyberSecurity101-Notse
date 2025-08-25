# Public Key Cryptography

Created: August 16, 2025 8:08 PM
How many times Reviewed: 0
Moved To Folder?: No
Select: Sunday
Subject: Cryptography

## Summary

## Notes

### What people expect when sending secure info

Authentication - Make sure you are communicating with the right person

Authenticity - Making sure what you receive is coming from a legit source 

Integrity - You want to ensure that no one is changing what you send 

Confidentiality - No one is listening in on what you send 

### Common use of Asymmetric Cryptography

In **asymmetric cryptography**, the goal is **not** to establish a shared key it is to enable **secure communication using a key pair**: a **public key** (shared) and a **private key** (kept secret).

However, **asymmetric cryptography can be used as part of a key exchange process** (like in TLS) to securely establish a **symmetric shared key** for faster encrypted communication.

### RSA

**What is RSA?**

- A public-key encryption algorithm
- used to securely transmit data over insecure channels
- uses factoring large prime numbers to create security.

**Important RSA terms** 

| Terms  | Meaning  |
| --- | --- |
| p,q | Two large prime numbers picked |
| `n = p x q`  | used as a part of both keys |
| `ϕ(n)` |  Totient function, used to calculate private key  |
| `e` | public exponent (part of public key) |
| `d` | Private exponent (part of private key) |
| `m` | Original message (plain text) |
| `c = m^e mod n` | encrypted message (ciphertext) |
| `m = c^d mod n` | Decrypted message  |

### Test

1. What four qualities do people expect when sending secure information?
2. What is the goal of asymmetric cryptography?
3. `True or False:`The purpose of asymmetric cryptography is to establish a shared symmetric key.
4. In RSA, what are p and q?
5. How is n calculated in RSA, and what is it used for?
6. What is ϕ(n) and why is it important?
7. Which values form the public key in RSA?
8. Which values form the private key in RSA?
9. Write the formula for RSA encryption.
10. Write the formula for RSA decryption.