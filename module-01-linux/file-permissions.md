# What are file permissions?

Imagine you have a file on your laptop containing important information, you may want:
1. yourself to be able to read it
2. yourself to be able to edit it
3. other users read it, but not edit it
4. Certain users not access it all.

## **Linux File Permissions**
Linux has a permission system that controls who can read, modify or execute files and who can access directories.

Linux permissions are built around three types of users.

| Category       | Meaning                              |
| -------------- | ------------------------------------ |
| **U – User**   | The file's owner.                    |
| **G – Group**  | Users belonging to the file's group. |
| **O – Others** | Everyone else.                       |
| **A – All**    | The owner, group, and others.        |

**Small note:** Remember that `a` represents all three categories, rather than being a separate user category.

### **Linux File Permission Types**

| Permission        | Symbol | Meaning                                                         |
| ----------------- | ------ | --------------------------------------------------------------- |
| **Read**          | `r`    | Allows users to view or read the contents of a file.            |
| **Write**         | `w`    | Allows users to modify or edit a file.                          |
| **Execute**       | `x`    | Allows users to execute or run a file as a program or script.   |
| **No permission** | `-`    | Means the user has no permission for that particular operation. |

Linux uses these three basic permissions (`r`, `w`, and `x`) to control what users can do with files and directories.


