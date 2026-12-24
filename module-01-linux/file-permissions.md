# What are file permissions?

Imagine you have a file on your laptop containing important information, you may want:
1. yourself to be able to read it
2. yourself to be able to edit it
3. other users read it, but not edit it
4. Certain users not access it all.

## Linux File Permissions
Linux has a permission system that controls who can read, modify or execute files and who can access directories.

Linux permissions are built around three types of users.

| Category       | Meaning                              |
| -------------- | ------------------------------------ |
| **U – User**   | The file's owner.                    |
| **G – Group**  | Users belonging to the file's group. |
| **O – Others** | Everyone else.                       |
| **A – All**    | The owner, group, and others.        |

`a` represents all three categories, rather than being a separate user category.

### Linux File Permission Types

| Permission        | Symbol | Meaning                                                         |
| ----------------- | ------ | --------------------------------------------------------------- |
| **Read**          | `r`    | Allows users to view or read the contents of a file.            |
| **Write**         | `w`    | Allows users to modify or edit a file.                          |
| **Execute**       | `x`    | Allows users to execute or run a file as a program or script.   |
| **No permission** | `-`    | Means the user has no permission for that particular operation. |

Linux uses these three basic permissions (`r`, `w`, and `x`) to control what users can do with files and directories.

### Now onto the practical:
I used the same platform for practice, which is Labex.
created a file called permission.txt and i view permissions using ls -l, screenshot below

<img width="1366" height="768" alt="Screenshot (28)" src="https://github.com/user-attachments/assets/c66e9e35-d6b1-4388-88bc-cc603b92793a" />

Before i go on, there was a mistake i made, in the screenshot i firstly used Ls -1(one): which means display files in a detail format.
you can see it returned the exact permission.txt, then i used ls -l(small letter of L): which means view file permission.

### understanding permission representation
in the screenshot, there is something that looks like this: -rw-rw-r-- 1 labex labex 0 Nov 29 11:12 permission.txt
we focus on this -rw-rw-r-- and leave every other detailed for now.

### breaking the permission down
rw-: is for user or owner, rw-: is for group, and r--: is for others
The first dash '-' indicates the file types and the remaining 9 characters represent permission


### The full strings: -rw-rw-r-- means:
| Strings  | Meaning                                    |
| ---------| ------------------------------------------ |
| `-`      | This is a regular file                     |
| rw-      | The owner can read, write, but not execute |
| rw-      | Group can read, write but cannot execute   |
| r--      | Others can read but cannot write or execute|

### understanding the first character `-` : this tells us it's a regular file, i may also encounter 
| Symbol    | Meaning                |
| ----------| -----------------------|
| `-`       | Regular file           |
| d         | directory (folder).    |
| L         | Symbolic link          |

for example, if you run: ls -l on a directory you might see drwxrwxr-x. the d at the beginning tell it's a directory.

### Changing of permission with Chmod
What is Chmod? means change mode. it's Linux command used to change files and directories permission. screenshot below for practical demonstration:

<img width="1366" height="768" alt="Screenshot (30)" src="https://github.com/user-attachments/assets/11d42d61-17a3-4316-a508-6efad3bf60a2" />

### Important operators used throughout the permission modification with Chmod
| Symbol    | Meaning                |
| ----------| -----------------------|
| +         | Add a permission       |
| -         | Remove a permission    |
| =         | Set permission exactly |

### Numeric Permissions
Linus also allows us to use numbers instead of letters with chmod. for example:
1. 4 = Read
2. 2 = Write
3. 1= execute
4. 0= No Permission

The interesting part is that we can add these numbers together
1. 7 = 4+2+1 = rwx
2. 6 = 4+2 = rw-
3. 5 = 4+1 = r-x
4. 4 = Read only (r--)

How does this work with chmod? for example: chmod 640 permission.txt
1. The first 6: user or owner get read and write but no execute permission
2. The second 4: The group get only read, but no write or execute permission
3. The third 0: others get no permission
4. permission.txt: the file we are modifying. screenshot below for practical demonstration:

<img width="1366" height="768" alt="Screenshot (34)" src="https://github.com/user-attachments/assets/a6c08510-0446-4f5f-b7a4-6ff10e423c19" />

one important thing to remember: Numeric chmod permissions use three digits in this format
X = Owner
Y = Group
Z = Others

### Chmod and directories
Permissions works slightly different on directories (folders)
1. r: Allows you to list the directory's contents.
2. w: Allows you to create, delete or rename entries inside the directory (usually alongside execute permission).
3. x: Allows you to enter or access the directory and access items inside it, subject to their permissions.
This is important in Linus Admininistration and DevOps.

 ### Practical demonstration that shows how chmod works with directories
 screenshot below:

 <img width="1366" height="768" alt="Screenshot (37)" src="https://github.com/user-attachments/assets/66089949-c81d-434b-92fb-a09099fe372a" />

Linux file permissions provide a way to control access to files and directories by determining who can read, write, or execute them. These permissions work alongside Linux users and groups, which will be covered in the next section.
