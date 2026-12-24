# What are users and groups in Linux?
users are simply the file's owner while groups are user's belonging to the file's group.

We remember that with chmod, we control what someone that can do with a file.
with chown, we control who own the file. for example when we create and run
1. touch permission.txt
2. Ls -l permission.txt.
we see something like this:






## Introducing Chown 
Chown, means change owner. for example:
Chown john permission.txt. this change the owner of permission.txt to john, assuming that users exists and have sufficient privileges.
