# Windows Command Line

Created: July 28, 2025 11:32 AM
How many times Reviewed: 3
Moved To Folder?: No
Select: Tuesday
Subject: OS

## Windows CL

This is some practice on the windows CL. This will help me learn to navigate through windows and utilize the CLI over the GUI.

## Why

Important IT skill.

## Notes

`ver` - check whay version of windows you are on

`systeminfo` - gives detailed info on the system as a whole.

`ipconfig` - This displays network information. doing /all at the end will show you more in depth info about the network.

`nslookup` - look up the ipadress of the desired website or connection

`ping` - sends a ICMP packet and listens for a response. This is good to see if you are able to reach a site in general.

`tracert` - trace route. This shows how many times you bounce between routers before connecting to the site and where those bounces are happening.

### **File managment**

`mkdir`- make directory

- `rmdir` to remove directory.

`move`- move a file. syntax “move “tagert_directory”

`cd`- prinited by itself it will post the working directory. By adding a taget you an move to it.

- use .. to move up one dir

`type`- this will list out the contents of a file. use “more” for large text files 

`dir`- Lists out all directories in your current path. This like “ls” in linux

### Task Managment

`tasklist` - list out all tasks. This will usually be really long. But you can narrow it down.

- `tasklist /FI “imagename eq proccess.exe”` - FI = Filter Image inside the “” the syntax is the word imageanme eq — then you specify the process after.

`taskkill` - “`taskkill /PID “PID here`”. This kills a specified task

## Test

- What command tells you which version of Windows you're currently using?

- You want to see your IP address and network configuration. What command do you run? What extra flag shows more detail?

- You want to check if you can reach a website like google.com. What command do you use? What kind of packets does it send?

- Which command lets you see each step your connection takes through different routers to a destination?

- How do you move up one directory when navigating with `cd`

- What's the difference between `type` and `more`? When would you use `more` instead?

- If you want to create a new folder called "logs", what command would you use?

- What command lists all files and folders in your current directory, like `ls` in Linux

- If you want to filter running tasks to just show “notepad.exe”, what full command would you use?

- A program is frozen. You see its PID is 1234. How do you force it to close from the command line?