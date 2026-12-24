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
Chown: means change owner. the structure is: Chown new_owner filename. for example: Chown john permission.txt. this attempt make john the owner of
permission.txt.
usually changing ownership require administrative privileges (Sudo) sudo: means Superdo.

### Changing group
we can also change the group associated  with the file using Chown still.
The syntax or structure is: Chown :groupname filename. for example: Chown :developers permission.txt. this changes file group to developers while 
keeping its current owner.

### Changing both owner and the group together
you can change both once by using: Chown new_owner name:groupname filename
for example: Chown john:developers permission.txt. This means owner becomes john and group become developers.

### practical using labex
An important practical point here, since we logged in as Labex we cannot normally chnaged the file's ownership to another using ordinary chown
the operation generally require administrative privileges.
our account belongs to the sudo group, so we used sudo
