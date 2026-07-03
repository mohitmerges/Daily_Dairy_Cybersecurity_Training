
# Day 10 – Linux Users and Security

**Date:** 3 July 2026  
**Domain:** Cybersecurity  
**Organization:** Novem Controls, Mohali

## Objective

To understand Linux user management, group management,
administrative privileges, authentication mechanisms,
and basic system security practices.

## Topics Covered

- Linux User Management
- Types of Users
- User and Group Administration
- Root User and Administrative Privileges
- Password Management
- Sudo and Su Commands
- Principle of Least Privilege
- Linux System Security

## Concepts Learned

### 1. Linux User Management

Linux is a multi-user operating system that allows
multiple users to access system resources according
to their assigned permissions and privileges.

User management helps maintain system security and
prevent unauthorized access.

### 2. Types of Users

| User Type | Description |
|---|---|
| Root User | Administrator with complete system privileges |
| Regular User | Normal user with limited permissions |
| System User | Account used by system services and applications |

### 3. User Management Commands

| Command | Description |
|---|---|
| whoami | Displays the current username |
| who | Displays currently logged-in users |
| id | Displays user and group information |
| useradd | Creates a new user account |
| userdel | Removes a user account |
| usermod | Modifies an existing user account |
| passwd | Sets or changes a user password |

Creating a new user:

```bash
sudo useradd -m trainee
```

Setting a password:

```bash
sudo passwd trainee
```

Displaying user information:

```bash
id trainee
```

### 4. Group Management

Groups are used to organize users and manage shared
access permissions efficiently.

| Command | Description |
|---|---|
| groupadd | Creates a new group |
| groupdel | Deletes an existing group |
| groups | Displays group memberships |
| groupmod | Modifies group information |

Creating a group:

```bash
sudo groupadd security
```

Adding a user to the group:

```bash
sudo usermod -aG security trainee
```

### 5. Root User

The root user is the administrative account in Linux.
It has extensive privileges to access files, modify
system configurations, install software, and manage
other users.

Unnecessary use of root privileges can increase
security risks.

### 6. Sudo and Su Commands

The sudo command allows authorized users to execute
specific commands with elevated privileges.

The su command allows a user to switch to another
user account.

| sudo | su |
|---|---|
| Executes commands with another user's privileges | Switches to another user account |
| Usually requires the current user's password | Usually requires the target user's password |
| Supports controlled administrative access | Can provide a complete user shell |

### 7. Linux Authentication Files

| File | Description |
|---|---|
| /etc/passwd | Contains user account information |
| /etc/shadow | Stores password hashes and password settings |
| /etc/group | Contains group information |
| /etc/sudoers | Defines sudo access privileges |

### 8. Password Security

Strong password management is essential for preventing
unauthorized access to Linux systems.

Recommended practices include:

- Using strong and unique passwords.
- Avoiding default passwords.
- Protecting password hashes.
- Disabling unnecessary user accounts.
- Enabling multi-factor authentication where supported.
- Changing compromised passwords immediately.

### 9. Principle of Least Privilege

The principle of least privilege states that users
and applications should receive only the minimum
permissions required to perform their assigned tasks.

It helps reduce:

- Unauthorized access.
- Accidental system modifications.
- Privilege misuse.
- Sensitive data exposure.
- Impact of compromised user accounts.

### 10. Linux Security Best Practices

- Regularly update system packages.
- Restrict unnecessary administrative privileges.
- Configure appropriate file permissions.
- Disable unused services.
- Monitor authentication and system logs.
- Protect sensitive configuration files.
- Avoid storing passwords in plaintext files.
- Remove unnecessary user accounts.

## Practical Activities

- Study of Linux user account management.
- Understanding user creation and modification.
- Exploring group management commands.
- Understanding root and regular user privileges.
- Study of password management mechanisms.
- Examination of Linux authentication files.
- Understanding the principle of least privilege.

## Tools and Commands Studied

- Linux Terminal
- Bash Shell
- useradd
- usermod
- passwd
- groupadd
- sudo
- su
- whoami
- id

## Learning Outcomes

- Understood Linux user and group management.
- Learned different types of Linux user accounts.
- Understood administrative privileges.
- Learned password management techniques.
- Identified differences between sudo and su.
- Understood the principle of least privilege.
- Learned basic Linux system security practices.
- Understood the importance of protecting credentials
  and sensitive configuration files.

## Conclusion

The tenth day of industrial training focused on Linux
user administration, authentication, and system security.
The session helped me understand how access control and
administrative privileges contribute to protecting
computer systems.

These concepts are also relevant to sensitive data
protection, credential exposure prevention, and secure
application development.
