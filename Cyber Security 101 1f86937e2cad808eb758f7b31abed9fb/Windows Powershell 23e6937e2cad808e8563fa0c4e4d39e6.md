# Windows Powershell

Created: July 28, 2025 1:29 PM
How many times Reviewed: 2
Moved To Folder?: No
Select: Wednesday
Subject: OS

## Summary

Learn more about the power behind powershell

## Why

Microsoft made this usable on linux, mac , and windows so its a common tool.

## Notes

**What is PowerShell -** Object oriented scripting made to help automate tasks. 

- Powershell commands are called cmdlets. cmdlets follow a verb-noun syntax. Always action first then object.

`Get-Help` - useful for fidning out more about cmdlets we want to use.

`Get-Command` - shows us all the commands

`alias` - shows nicknames or alias’s for cmdlets

### Navigating File System in Powershell

`Get-ChildItem` - This is ls in linux or dir in windows cmd.

`Set-Location` - This is the cd command

`New-Item` - makes a new item you need to specify the path and the type with -path “” and -type “”.

`Get-Content` - This works like cat in linux or type in windows 

`Remove-Item` - Rmdir counterpart

`Copy-Item` - copies item set -path “” and -destination “”

### Sorting and Piping

`Select-String` - This is like the grep command in linux. Super useful to know. To use specify the `-path` you wish to look into and the `-pattern` that you want to find.

`Where-Object` - Using this can help filter out things that we want. it will display only the things that you set by doing.

- Where-Object -Property “extension” eq “.txt”

`Sort-Object` - This sorts everything you are searching for can specify how want sorted.

`Selec-Object` - this will display the details you want like Name,Length, etc 

 

### System and Networking info

`Get-ComputerInfo` - This is like system info. Gives you detailed breakout of system info

`Get-LocalUser` - Shows all the local accounts on the systems PC

`Get-NetIPConfiguration` - Provides detailed info about the network interfaces on the system.

`Get-NetIPAddress` - shows detailed for all IP addresses configured on the system even if not active.

### System Analysis good for IR

`Get-Process` - Lists out a detailed view of all currently running processes including cpu and memory usage. great for trouble shooting

`Get-Service` - Shows all services running, paused or stopped. extremely useful!!!

`Get-NetTCPConnections` - Displays current TCP connection with both local and remote endpoints. Extremely handy for Incident response to monitor connections.

`Get-FileHash` - This generated file hashes which is critical in incident response.

### Scripting

Learn more on your own but the first command we are going to learn is the Invoke-Command. This runs a script on a remote PC.

to use you need to,,

- `Invoke-Command -computername "name of pc connecting to"`
- If you need to enter credential, then enter the file path and the password to execute a command

### Test

- **What is the syntax structure that all PowerShell cmdlets follow? Give an example.**
- **Which command helps you find more information about a specific cmdlet?**
- **What’s the PowerShell equivalent of the `cd` command in Linux/Windows CMD?**
- **What does `Get-ChildItem` do, and what is its Linux/CMD counterpart?**
- **How do you search a file for specific text using PowerShell? Name the cmdlet and its two key parameters.**
- **How do you filter a list of items based on a specific property? Give a short example using file extension.**
- **Which cmdlet shows detailed info about all network interfaces on your system?**
- **What’s the difference between `Get-NetIPAddress` and `Get-NetIPConfiguration`?**
- **Which command helps detect suspicious network activity by listing active TCP connections?**
- **How do you remotely execute a script or command on another PC? What’s the basic syntax of that cmdlet?**