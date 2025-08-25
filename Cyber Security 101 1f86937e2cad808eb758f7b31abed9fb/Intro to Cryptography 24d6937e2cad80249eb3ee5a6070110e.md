# Intro to Cryptography

Created: August 12, 2025 2:25 PM
How many times Reviewed: 0
Moved To Folder?: No
Select: Sunday
Subject: Cryptography

## Summary

This section will go over the basics of cryptography. I will earn why its used and establish foundational knowledge on the topic. 

## Notes

### Important Cryptography Terms

`Plaintext` - Anything sent in raw format. Pictures, videos, words, etc are all plain text 

`Ciphertext` - This is the text that is unreadable and secure after the encryption process 

`Cipher` - This is the algorithm that transforms plaintext to ciphertext and back

`Key` - string of bits the cipher uses to encrypt or decrypt data. In general, the used cipher is public knowledge; however, the key must remain secret unless it is the public key in asymmetric encryption

`Encryption` - Process in which you transfer plaintext into cipher text using a cipher and a key. The choice of cipher is known unlike the key.

`Decryption` - Process of converting cipher text into plain text.

### Secure Message Basic Process

Step 1: Sender sends a message in plain text. 

Step 2: Plain text enters encryption phase where it uses a secure key to encrypt the message. 

Step 3: The ciphertext gets sent out securely

Step 4: Using the recipients key the message gets decrypted back into plaintext.

### Example of Historical Cipher

**Cesar Cipher** - This cipher is consider insecure now due to its simplicity to crack and how little possible keys there are. But it is still useful to know none the less.

The Cesar cipher takes all the letters and shifts them to the right by x amount. For example if we used the Cesar cipher with `key 3` the text Hello would be encrypted to `Khoor` 

- H —> K
- e —> h
- l —> o
- l —> o
- o —> r

### The Two Types Of Encryption

**Symmetric Encryption** 

In symmetric encryption both parties have the same private key used to both encrypt and decrypt a message. This can be hard to keep secure. You need to find a way for both parties to have the same private key without anyone intercepting the message. 

**Asymmetric / Public Key Encryption**  

In this form of encryption both the sender and recipient will have access to a public key and will use that public key to generate their own private keys.

Both parties will use their own key AND the public key to encrypt/decrypt messages. Due to the added complexity this form of Encryption is slower and uses more bits than its counterpart.

### Basic Math

**XOR Operator** 

XOR = exclusive or. when encoding data if two entries are the same it will = 0 and if one is different from the other it will = 1 

![image.png](Intro%20to%20Cryptography%2024d6937e2cad80249eb3ee5a6070110e/image.png)

**Modulo Operation**

The operator % is very important in cryptography. You take x%y and take the remainder of what’s left after putting y into x 

Example.

- `30%5 = 0`  This is because 5 goes cleanly in 30
- `33%5 = 3` This is because after input 5 into 30 you are left with 3 and cannot keep dividing.

### Test

1. What is plaintext?
2. What is ciphertext?
3. What is a cipher?
4. What is a key used for in encryption?
5. What does encryption do?
6. What does decryption do?
7. Why must the key stay secret in symmetric encryption?
8. Why is Caesar cipher considered insecure?
9. Encrypt the word “DOG” using Caesar cipher with key = 1.
10. What’s the main difference between symmetric and asymmetric encryption?
11. Why is asymmetric encryption slower than symmetric?
12. What’s the result of 1 XOR 1?
13. What’s the result of 1 XOR 0?
14. What does the modulo % operator return?
15. What is 27 % 4?