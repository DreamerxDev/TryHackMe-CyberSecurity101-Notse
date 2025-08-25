# 7/24 Active Directories

Created: July 24, 2025 4:05 PM
How many times Reviewed: 2
Moved To Folder?: No
Select: Thrusday
Subject: Admin

## Active Directories

Here I will learn about activce directories and their importance to IT.

## Why

Active directories are used at all big companies so this wil be a need to know for IT and cyber sec.

## Notes

**Active Directory** is a Windows-based service that runs on domain controllers. It allows administrators to manage users, PCs, and permissions across the entire network.

### Security Principles

These types of objects can be authenticated by the domain controller and be assigned resources like files or printers.

These would be 

- Users
    - Person user - this is an account
    - Service user - service that is limited to only their purpose
- Machines

### Organizational Units (OU)

These are groups that can have their own separate permissions. If you have HR, IT, and design orgs you can split up their permissions and group them by using OU’s

### Some user tips

By going to the OU you can find a user and reset their password. This is helpful to know

**Managing users in OU you can do a few things.**

- Delete OU’s by going to advanced setting in “view” then disabling deletion protection for target.
- Delete, Disable, change password, or move users
- Delegate permission for specific user.

### GPO - Group Policy Objects

These are policies that you can create to enforce what users, machines, or servers can do.

There are tons of policies so look through them in the future.

How create and apply new policies.

- Go to where the polices are and click “new”
- Name the policy
- Create the paramaters and choose machine or user.
- Drag the new GPO onto the groups you want effected
    - (note that if you put the GPO on a parent all children will inherit the GPO.

### Authentication

two type of auth for the systems

**`Kerberos` -** Main method in modern systems. 

**`NetNTLM` -** Legacy method used for old systems 

`TGT- Ticket Granting ticket`

- When auth sucess you will get TGT’s to log into servies with

`Sessions key`

- Granted to user on sucseesful auth. This is used along side the TGT

`TGS - Ticket Granting Service`

- When reciving TGT the TGS will allow access to the specified service along side a `Service Session Key.`