# Linux Advanced-Fu

Created: July 29, 2025 6:34 PM
How many times Reviewed: 1
Moved To Folder?: Yes
Select: Sunday
Subject: OS

`regex (regular expressions)` - these are used to filter through and find exact data you want. there are tons of ways to use it.

- [ ] - this can search for multiple letters at a time like a-e or A-E
- beginning a line with `^` would find word next to it
- end of a line with `$` would look for the word behind it and those behind it.
- `.` using this with a letter in front of it will find matches with that single character

### Vim

When searching through vim you can use “n” to go forward and “N” to go backwards in the file.

`/word` - searches the input word and starts from the beginning

`?word` - searches for input word but starting backwards 

### Navigating Vim

Move up - `k`

Move down - `j`

Move left - `h`

Move right - `l`

### Appending text

When in vim you cant type right away so you have to press one of the keys bellow to edit text. To go back to command mode press `esc`

| **Button** | **Effect** |
| --- | --- |
| i | insert text before cursor  |
| O | insert text on the previous line |
| o | insert text on the line  |
| a | append text after the cursor  |
| A | append text at the end of the line |

### Vim Editing

| **Command** | **Effect** |
| --- | --- |
| x | used for cutting and deleting text  |
| dd | used to delete current line |
| y | tank or copy whatever is selected |
| yy | tank or copy the current line |
| p | Paste the copied text before the cursor  |

### Vim Saving and Exiting

| **Command** | **Effect** |
| --- | --- |
| :w | writes and saves the file  |
| :q | Quit |
| :wq | Write then quit  |
| :q! | Quit without saving the file |
| ZZ | also writes and Quits |
| u | Undo |
| Ctrl-r  | Redo |