
# Day 9 – Linux File System and Permissions

**Date:** 2 July 2026  
**Domain:** Cybersecurity  
**Organization:** Novem Controls, Mohali

## Objective

To understand the Linux file system hierarchy, file
ownership, access permissions, and their importance
in protecting sensitive system information.

## Topics Covered

- Linux File System Hierarchy
- Types of Files in Linux
- Absolute and Relative Paths
- File Ownership
- File and Directory Permissions
- Symbolic and Numerical Permissions
- chmod, chown and chgrp Commands
- Importance of File Security

## Concepts Learned

### 1. Linux File System

The Linux file system organizes files and directories
in a hierarchical structure. The root directory (/)
is the starting point of the entire file system.

### 2. Linux Directory Structure

| Directory | Description |
|---|---|
| / | Root directory |
| /home | Personal directories of users |
| /root | Home directory of the root user |
| /etc | System configuration files |
| /bin | Essential executable commands |
| /var | Log files and variable data |
| /tmp | Temporary files |
| /usr | User applications and utilities |
| /dev | Device files |
| /boot | Boot-related files |
| /proc | Process and kernel information |
| /opt | Optional application software |

### 3. Absolute and Relative Paths

- **Absolute Path:** Specifies the complete location
  of a file starting from the root directory.

  Example: /home/user/documents/file.txt

- **Relative Path:** Specifies the location of a file
  relative to the current working directory.

  Example: documents/file.txt

### 4. File Ownership

Linux assigns ownership to files and directories
using three categories:

- **User (u):** The owner of the file.
- **Group (g):** Users belonging to the assigned group.
- **Others (o):** All remaining users.

### 5. File Permissions

Linux provides three basic types of permissions.

| Permission | Symbol | Numerical Value |
|---|---|---|
| Read | r | 4 |
| Write | w | 2 |
| Execute | x | 1 |
| No Permission | - | 0 |

File permissions can be viewed using:

```bash
ls -l
```

Example output:

```text
-rwxr-xr-- 1 user user 1024 Jul 2 notes.txt
```

Permission breakdown:

```text
-     rwx     r-x     r--
|      |       |       |
Type  Owner   Group   Others
```

### 6. Numerical Permissions

Numerical permissions are calculated by adding
the values of individual permissions.

| Value | Permission |
|---|---|
| 0 | No permission |
| 1 | Execute only |
| 2 | Write only |
| 3 | Write and execute |
| 4 | Read only |
| 5 | Read and execute |
| 6 | Read and write |
| 7 | Read, write and execute |

Example:

```bash
chmod 754 notes.txt
```

Here:

- Owner: Read, Write and Execute
- Group: Read and Execute
- Others: Read only

### 7. Symbolic Permissions

Symbolic notation uses letters and operators to
modify file permissions.

```bash
chmod u+x script.sh
chmod g-w notes.txt
chmod o-r notes.txt
```

- + adds a permission.
- - removes a permission.
- = assigns specific permissions.

### 8. File Ownership Commands

The chown command changes the owner of a file.

```bash
sudo chown username notes.txt
```

The chgrp command changes the group ownership
of a file.

```bash
sudo chgrp groupname notes.txt
```

### 9. Sensitive Linux Files

| File | Purpose |
|---|---|
| /etc/passwd | Stores user account information |
| /etc/shadow | Stores password hashes and password settings |
| /etc/group | Stores group information |
| /etc/sudoers | Defines administrative privileges |
| /etc/hosts | Stores local hostname mappings |

These files require appropriate access controls
to prevent unauthorized access and modification.

### 10. Importance of File Permissions in Cybersecurity

Incorrect file permissions can expose confidential
information, credentials, configuration files,
and other sensitive data.

Security measures include:

- Applying the principle of least privilege.
- Restricting access to confidential files.
- Avoiding unnecessary write permissions.
- Protecting system configuration files.
- Regularly reviewing file ownership.
- Identifying insecure file permissions.
- Preventing unauthorized file execution.

## Practical Activities

- Exploring the Linux file system hierarchy.
- Creating files and directories.
- Viewing file permissions using ls -l.
- Modifying permissions using chmod.
- Understanding file and group ownership.
- Practicing symbolic and numerical permissions.
- Identifying security risks associated with
  excessive file permissions.

## Tools and Commands Used

| Command | Purpose |
|---|---|
| ls -l | Displays detailed file permissions |
| chmod | Modifies file permissions |
| chown | Changes file ownership |
| chgrp | Changes group ownership |
| stat | Displays detailed file information |
| pwd | Displays the current directory |
| whoami | Displays the current username |
| id | Displays user and group information |

## Learning Outcomes

- Understood the Linux file system hierarchy.
- Learned absolute and relative file paths.
- Understood file ownership and access permissions.
- Learned symbolic and numerical permission methods.
- Understood how to modify file permissions.
- Identified security risks associated with
  improper access controls.
- Developed knowledge of sensitive file protection.

## Conclusion

The ninth day of industrial training focused on
Linux file systems, ownership, and access permissions.
The session helped me understand how Linux protects
files and directories against unauthorized access.

These concepts are important for cybersecurity,
particularly in identifying insecure configurations,
protecting sensitive information, and preventing
accidental data exposure.
