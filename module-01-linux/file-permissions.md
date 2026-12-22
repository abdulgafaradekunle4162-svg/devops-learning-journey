# What are file permissions?

Imagine you have a file on your laptop containing important information, you may want:
1. yourself to be able to read it
2. yourself to be able to edit it
3. other users read it, but not edit it
4. Certain users not access it all.

Linus has a permission system that controls who can read, modify or execute files and who can access directories.
Linus permissions are built around three types of users.

| category|   | Meaning |
| U-User       The file's owner
| G-group         Users belonging to the file's group
| O-others        Everyone else
| a-all           owner, groups and others
