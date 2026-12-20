# What is the Command Line?
The command line is a text-based interface that allows users to interact with a computer by typing commands to perform different tasks.

**##Basic Linux Command Lines**

| Command | Description                                           |
| ------- | ----------------------------------------------------- |
| `pwd`   | Displays the current working directory.               |
| `ls`    | Lists files and folders  in the current directory.    |
| `cd`    | Changes the current working directory.                |
| `mkdir` | Creates a new directory or folder.                    |            |
| `touch` | Creates a new empty file.                             |
| `cp`    | Copies files and directories.                         |
| `mv`    | Moves or renames files and directories.               |
| `rm`    | Removes files and directories.                        |
| `echo`  | it simply display text                                |
| `cat`   | Displays the contents of a file.                      |
| `clear` | Clears the terminal screen.                           |

**### Practical exercise**
This is where i was able to demonstrate the above commands using a free lab, called Labex, as at today 20/12/2026 the lab is free and 
only last for 60 minutes per session, it gave 3 sessions per day, you can upgrade to premium version for better experience. link below this lesson

<img width="1366" height="768" alt="basic-linux-commands png" src="https://github.com/user-attachments/assets/79fca321-f9aa-4763-b9d8-7b0af9f53233" />

The lab (labex) link

[Your First Linux Lab]([https://labex.io/labs/linux-your-first-linux-lab-270253]

### The Mistake I Made and How I Corrected It

If you look at the screenshot, you'll notice that I was trying to remove a directory named `Gaffy`.

Initially, I tried using just `rm`, but I discovered that `rm` without additional options cannot remove a directory.

Here's what I learned:

- `rmdir` is used to remove empty directories.
- `rm -r` is used to remove directories containing files or other directories.
- Be careful with rm -r, because it can delete files and directories permanently.

This helped me understand the difference between deleting files and removing directories in Linux.
Now, i can confidently use those commands, mistake can still happen, even the best of DevOps engineers still do, but learning to correct it is very
important.

