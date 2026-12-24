# What are users and groups in Linux?
users are simply the file's owner while groups are user's belonging to the file's group.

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

### practical using labex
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


