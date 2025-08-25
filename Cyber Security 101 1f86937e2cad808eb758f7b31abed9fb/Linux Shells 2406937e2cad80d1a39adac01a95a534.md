# Linux Shells

Created: July 30, 2025 11:08 AM
How many times Reviewed: 2
Moved To Folder?: Yes
Select: Friday
Subject: OS

## Summary

This talks about some of the basics of linux shells. Will cover some of the different types of shells as well as how they work.

## Why

Helps learn how to script

## Notes

### Types of Shells

Bash - Standard shell

Fish - More user friendly and customizable.

zsh - slower but offers a mix of pros from each of the other shells.

### Scripting in bash with nano

**Creating and saving the script** 

**Step 1 Create the Script**

- Use `nano script_name.sh` to create. .sh is esentail to add at the end.

**Step 2 Defining the interpreter** - You need to do this for every script it tells the script where to execute. 

- Define by doing `#! /bin/bash`

**Step 3 Create and save the script**

**Step 4 Give permissions** 

- Give persmission by using the command `chmod +x script_name.sh` makes executable

**You can use…**

loops with - `for i in {} do ... done`

conditionals with - `if.. else... fi` ..

**Gotchas**

`fi` - this is used at the end of if statments

`$` - when refrencing a variable put $ in frony of it.

`“”` - no spaces between the quotes.

### Test

1. What command do you use to create a script called `start.sh` using the nano editor?
2. Why is the `#! /bin/bash` line necessary at the top of a script?
3. What does the `.sh` at the end of a script filename represent or signal?
4. What command would you use to make a script executable?
5. In Bash scripting, what symbol do you use to reference a variable?
6. What keyword is used to close an `if` statement in Bash?
7. Fill in the blanks to complete a basic loop structure in Bash:
for i in ____; do echo $i; ____
8. What would this script output?
#! /bin/bash
name="Eric"
echo "Hello $name"
9. In an `if` statement block, what word follows the condition and code to run if the condition is **not** true?
10. True or False: Bash is generally faster than Zsh.