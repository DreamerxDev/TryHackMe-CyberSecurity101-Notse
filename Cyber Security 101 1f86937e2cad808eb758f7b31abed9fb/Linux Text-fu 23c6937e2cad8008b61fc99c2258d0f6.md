# Linux Text-fu

Created: July 25, 2025 5:58 PM
How many times Reviewed: 1
Moved To Folder?: Yes
Select: Sunday
Subject: OS

# Disclaimer

Make sure to use the “man” command to dig deeper into these when you use them. They are powerful and the flags make them more specific. 

## Text Fu

`">"` - This changes where the output will go. If what you are directing it to does not exist this will create it. If it does exist it will override it.

`">>"` - This does the same thing as above but appends the output to whatever you are sending it to instead of deleting.

`<` - This operator “stdin” (standard in) takes the contents it points to and executes the command in front of is like. cat < lol.txt feeds the contents of lol.txt to cat.

`env` - Find your environment variables 

`cut` - can cut out specified text from a document. Look up what you need.

`paste` - takes the contents of two files and put them together side by side.

`head` - command is used to display the first 10 lines of a file. Use the `-n` flag to specify how many lines to show. Example: `head -n 5 log.txt` shows the first 5 lines of `log.txt`.

`tail` - same as head but its the last 10 instead of the first 10 lines of a file. Use the “-f” flag to have the output update alongside the file

`join` - this operator allows you to join two files that have a common reference point in column one . like in the example both files are order with 1, 2

| File1.txt | File2.txt |
| --- | --- |
| 1 John | 1 Doe |
| 2 Alice  | 2 Parker |

`sort` - sorts line alphabetically

- -r , reverse sort
- -n , numerical sort

`tr` - change text. like delete, change to caps, etc.

`uniq` - this removes duplicates in a file. Note it will only remove duplicates if they are next to each other. So if a file is unsorted to `sort | uniq` to sort the file.

- -u, show only unique
- -d, show only duplicates
- -c, show how many duplicates

`wc` - displays number of lines, words, and bytes.

### IMPORTANT.

`2>` -  This takes the stderr (standard error) message and moves it to a destination. Good for debugging.

`|` - This is the pipe operator. it takes the first command then uses its output for the next commands input. Example ls | grep “.txt” would list everything then use that list to execute grep to look for only things with .txt

`nl` - this will number all the lines in a file for you 

`grep`- one of the most used commands. This lets you search for specific words or patterns. learn this!!