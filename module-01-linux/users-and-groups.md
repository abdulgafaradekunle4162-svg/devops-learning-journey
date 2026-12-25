# What are users and groups in Linux?
users are simply the file's owner while groups are user's belonging to the file's group.

### **Some important Linux commands**

| Command    | Purpose                                                             |
| ---------- | ------------------------------------------------------------------- |
| `whoami`   | Displays the current logged-in username.                            |
| `id`       | Displays a user's UID, GID, and group memberships.                  |
| `useradd`  | Creates a new user account.                                         |
| `usermod`  | Modifies an existing user account.                                  |
| `userdel`  | Deletes a user account.                                             |
| `groupadd` | Creates a new group.                                                |
| `groupdel` | Deletes a group.                                                    |
| `groups`   | Displays the groups a user belongs to.                              |
| `passwd`   | Changes a user's password.                                          |                            
| `sudo`     | Executes commands with elevated privileges, subject to permissions. |
| `Chown`    | Change owner of a user account                                      |


We remember that with chmod, we control what someone that can do with a file.
with chown, we control who own the file. for example when we create and run
1. touch permission.txt
2. Ls -l permission.txt.
we saw something like this: -rw-rw-r-- 1 labex labex 0 Nov 29 11:12 permission.txt. Here we focus on the two:  labex labex.
The first Labex: The user who own the file.
The second Labex: The group associated with the file.


## Introducing Chown 
Chown: means change owner. the structure is: **Chown new_owner filename**. for example: Chown john permission.txt. this attempt make john the owner of
permission.txt.
usually changing ownership require administrative privileges (Sudo) sudo: means Superdo.

### Changing group
we can also change the group associated  with the file using Chown still.
The syntax or structure is: **Chown :groupname filename**. for example: Chown :developers permission.txt. this changes file group to developers while 
keeping its current owner.

### Changing both owner and the group together
you can change both once by using: **Chown new_owner name:groupname filename**
for example: Chown john:developers permission.txt. This means owner becomes john and group become developers.

### Class practical using labex
An important practical point here, since we logged in as Labex we cannot normally chnaged the file's ownership to another using ordinary chown
the operation generally require administrative privileges.
our account belongs to the sudo group, so we try used sudo.

1. i use Whoami- to know where we are, the username.
2. i use groups- to know the groups it belongs to
3. i use getent group- to get the groups known to the system
screenshot images below that demonstrate it:

<img width="1366" height="768" alt="Screenshot (38)" src="https://github.com/user-attachments/assets/6c1a23c0-1c15-42d2-9ca3-3a1d9c01cbc6" />
<img width="1366" height="768" alt="Screenshot (39)" src="https://github.com/user-attachments/assets/dc2a3085-4a44-45fe-a503-160d94b469f1" />
<img width="1366" height="768" alt="Screenshot (40)" src="https://github.com/user-attachments/assets/85a5048f-0c1e-47bc-a7f3-a94e1e24697f" />

### understanding the outputs
screenshot 2 and 3 shows the groups known to the system. every line follows this structure:
groupname:xgroupID:memebers
for example: Public:x:5002:labex, this means
1. public= Groupname
2. x= place holder for protected group password information.
3. 5002= Group ID (GID)
4. Labex: user who belongs to the group
Another Example:
ssl-certicicate:x:121:labex. This tells us that Labex belongs to the ssl-cert group.

Screenshot 3 show how i changed the group to public, both the user or owner and the group was labex but after i ran the syntax and listed it 
out with ls -l the groupname came out as Public.

### Creating of Linux users
creating and managing Linux users and groups.
Linux provides a command called useradd from creating new user accounts.
Basic Syntax: **Sudo useradd username**

**The screenshot below demonstrate how i create and manage a user account called john: A class practical**:
These are what we achieved: 
1. Check if the user name john already exist
2. Add or create the user
3. ID: User ID (UID) and Group ID (GID)
4. check the group user belongs to
5. check whether his home directory actually exist
6. give user john ownership of his home directory
7. verify his home directory

<img width="1366" height="768" alt="Screenshot (41)" src="https://github.com/user-attachments/assets/0784e7ca-6af2-4196-88db-e891c21ed35d" />
<img width="1366" height="768" alt="Screenshot (42)" src="https://github.com/user-attachments/assets/7d094190-4c68-4588-bf41-99614cc49bc1" />
<img width="1366" height="768" alt="Screenshot (44)" src="https://github.com/user-attachments/assets/db648c0c-6c26-4fd9-b48a-15ba66fa0d8d" />
<img width="1366" height="768" alt="Screenshot (47)" src="https://github.com/user-attachments/assets/6e6b9c2b-a13a-49a4-8068-40b799ded050" />

**The mistake i made in the fourth screenshot image is this**:
when i try to check whether john home directory actually exist, using command line: **Ls -ld/home/john**. the output said no home directory, so we had to create the home directory separately using **sudo mkdir -p /home/john**. and when we **Ls -ld/home/john** it displayed the home directory for us. we can also create a user account automatically with their home directly by adding (-m) to the command: **sudo useradd -m john**

### Managing Linux users
These are what we achieved:
1. Set a password for user john
2. Id again
3. create group called **developers**
4. verify it
5. Add john to the **developers** group
6. Delete user john account and his home directory.
7. Delete the group he belongs to

 **screenshot below for demonstration**:
<img width="1366" height="768" alt="Screenshot (48)" src="https://github.com/user-attachments/assets/80dc5971-9c37-44bb-bac2-a78ac7ce96db" />
<img width="1366" height="768" alt="Screenshot (49)" src="https://github.com/user-attachments/assets/00c7db18-5185-416b-9251-a91c44767838" />
<img width="1366" height="768" alt="Screenshot (50)" src="https://github.com/user-attachments/assets/a3fbac8c-cee0-4006-899a-e2f452f1d626" />
<img width="1366" height="768" alt="Screenshot (51)" src="https://github.com/user-attachments/assets/c4827bed-92e7-4e1c-aa45-e62ac52f0f65" />

## This is Another practical exercise
These are what i achieved:
1. Create developer1 with a home directory
2. Check UID, GID and groups
3. Display account information
4. Set the user's password
5. Create backend and frontend groups
6. Add developer1 to both groups
7. Verify group membership
8. Create project-work/app.txt
9. Change its owner and group
10. Verify ownership
11. Delete developer1 and home directory
12. Delete backend and frontend groups

**Screenshot below for demonstration**

<img width="1366" height="768" alt="Screenshot (53)" src="https://github.com/user-attachments/assets/99a77f4a-4d02-4094-a8d3-ffe65048a18c" />
<img width="1366" height="768" alt="Screenshot (54)" src="https://github.com/user-attachments/assets/52d74c52-fe8f-42c7-aa50-ae36fa4fc79e" />
<img width="1366" height="768" alt="Screenshot (55)" src="https://github.com/user-attachments/assets/19eed3c6-732b-4dc3-92e1-ed48c73893f1" />
<img width="1366" height="768" alt="Screenshot (56)" src="https://github.com/user-attachments/assets/541a680b-8aae-40da-9edb-4b6b3fd00301" />
<img width="1366" height="768" alt="Screenshot (57)" src="https://github.com/user-attachments/assets/4fd0956d-1a67-4651-9242-3f1f9cb14d82" />
<img width="1366" height="768" alt="Screenshot (58)" src="https://github.com/user-attachments/assets/1a6b8a81-69b5-4d2c-9ed2-f49525b42511" />

### The Mistake I Made and How I Corrected It
While trying to change the ownership of `project-work/app.txt`, I created a directory named `project-work/` and entered it.
I also created a file inside it named `app.txt`. I successfully changed the ownership of the file and was able to list it.
However, when I tried to list the `project-work/` directory again, Linux displayed **"No such file or directory."**
The reason was that I was already inside the `project-work/` directory. By trying to list `project-work/` again, Linux was looking for another directory with the same name inside my current directory.
Since that directory didn't exist, it returned the error.
**What I learned:** Always be aware of your current working directory when navigating the Linux filesystem. Using `pwd` helps you confirm your current location.

### The same exercise in one clean image below:

<img width="1366" height="768" alt="Screenshot (59)" src="https://github.com/user-attachments/assets/9332ba85-5d09-48a5-8107-a9462e582203" />



### **Commands used throughout the exercises**

| Command                            | What i learned                    |
| ---------------------------------- | --------------------------------- |
| `sudo useradd `                    | Create a user                     |
| `id john`                          | Check user's UID and GID          |
| `getent passwd username`           | View user account information     |
| `sudo mkdir -p /home/username`     | Create a home directory           |
| `sudo useradd -m username`         | Create both user & home directory |
| `ls -ld /home/username             | Check home directory exist        |
| `sudo chown john:john /home/usern` | Assign ownership                  |
| `sudo passwd username`             | Set user's password               |
| `sudo groupadd groupname`          | Create a group                    |
| `sudo usermod -aG groupname usern` | Add user to a supplementary group |
| `groups username`                  | Check user group memberships      |
| `sudo userdel username`            | Delete user account only          |
| `sudo userdel -r username``        | Delete user account & homediretory| 
| `sudo groupdel groupname`          | Delete user group                 | 


### Conclusion
Understanding Linux users and groups helps us manage user accounts, group memberships, and file ownership, making it easier to control access and permissions within a Linux system.
