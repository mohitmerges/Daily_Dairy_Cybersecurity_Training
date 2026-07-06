
# Day 11 – Linux Security Utilities

**Date:** 6 July 2026  
**Domain:** Cybersecurity  
**Organization:** Novem Controls, Mohali

## Objective

To understand various Linux security utilities used
for system monitoring, file analysis, data protection,
network security, and identification of security risks.

## Topics Covered

- Introduction to Linux Security Utilities
- File Searching and Analysis
- Regular Expressions
- File Integrity Verification
- Hashing Utilities
- System Monitoring Commands
- Network Monitoring Utilities
- Sensitive Information Detection

## Concepts Learned

### 1. Linux Security Utilities

Linux provides various command-line utilities that
help cybersecurity professionals monitor systems,
analyze files, identify vulnerabilities, and detect
suspicious activities.

### 2. Grep Command

The grep command is used to search for specific
words or patterns inside files.

```bash
grep "password" sample.txt
```

Searching without case sensitivity:

```bash
grep -i "password" sample.txt
```

Searching recursively through a directory:

```bash
grep -r "api_key" ./project
```

This utility is useful for identifying accidentally
exposed credentials and sensitive information in
authorized project files.

### 3. Find Command

The find command locates files and directories
based on specified conditions.

```bash
find . -name "*.txt"
```

Searching for configuration files:

```bash
find . -name "*.conf"
```

Searching for environment files:

```bash
find . -name ".env"
```

### 4. Regular Expressions

Regular expressions are patterns used to search,
match, and extract specific information from text.

They are useful for identifying:

- Email addresses.
- IP addresses.
- API keys.
- Password patterns.
- Access tokens.
- Sensitive configuration values.

Example:

```bash
grep -E "[0-9]+" sample.txt
```

Regular expressions are widely used in automated
security analysis and sensitive data detection.

### 5. File Integrity Verification

File integrity verification ensures that a file
has not been modified or corrupted unexpectedly.

Hashing algorithms generate a fixed-length message
digest representing the contents of a file.

| Utility | Purpose |
|---|---|
| md5sum | Generates an MD5 hash |
| sha1sum | Generates a SHA-1 hash |
| sha256sum | Generates a SHA-256 hash |
| sha512sum | Generates a SHA-512 hash |

Example:

```bash
sha256sum sample.txt
```

Comparing a file's hash with a trusted reference
hash helps identify unexpected modifications.

SHA-256 is preferred over MD5 and SHA-1 for
security-sensitive integrity verification.

### 6. File Analysis Utilities

| Command | Purpose |
|---|---|
| file | Identifies the type of a file |
| stat | Displays file metadata |
| strings | Extracts readable strings from files |
| wc | Counts lines, words, and bytes |
| head | Displays the beginning of a file |
| tail | Displays the end of a file |
| diff | Compares the contents of files |

Example:

```bash
file sample.txt
stat sample.txt
strings sample.bin
```

These utilities help examine file contents,
properties, and potentially sensitive information.

### 7. System Monitoring Utilities

| Command | Purpose |
|---|---|
| ps | Displays process information |
| top | Provides real-time process monitoring |
| free | Displays memory usage |
| df | Displays file system disk usage |
| du | Displays file and directory sizes |
| uptime | Displays system uptime and load |

System monitoring helps identify abnormal resource
consumption and suspicious processes.

### 8. Network Security Utilities

| Utility | Purpose |
|---|---|
| ping | Tests network reachability |
| ss | Displays network socket information |
| netstat | Displays network connections |
| traceroute | Identifies network paths |
| nslookup | Queries DNS information |
| tcpdump | Captures and analyzes network packets |

These utilities assist in monitoring network
communication and identifying unusual activity.

### 9. Sensitive Information Detection

Sensitive information may be accidentally stored
inside source code, documents, configuration files,
and project directories.

Common examples include:

- Hardcoded passwords.
- API keys.
- Authentication tokens.
- Database credentials.
- Private keys.
- Personal information.
- Confidential configuration details.

Linux utilities such as grep, find, and strings
can assist in identifying potentially exposed
information.

These concepts are also relevant to the development
of automated sensitive data detection systems.

## Practical Activities

- Study of Linux security utilities.
- Searching text patterns using grep.
- Locating specific files using find.
- Understanding regular expression patterns.
- Studying file integrity using hash values.
- Examining file properties and metadata.
- Exploring system monitoring commands.
- Understanding sensitive information detection.

## Tools and Utilities Studied

- Linux Terminal
- Bash Shell
- Grep
- Find
- Strings
- SHA-256
- Stat
- Top
- Netstat
- Tcpdump

## Learning Outcomes

- Understood the importance of Linux security utilities.
- Learned file searching and pattern matching techniques.
- Understood the fundamentals of regular expressions.
- Learned file integrity verification using hashing.
- Developed knowledge of file metadata analysis.
- Understood system and network monitoring utilities.
- Learned basic techniques for identifying exposed
  credentials and sensitive information.

## Conclusion

The eleventh day of industrial training focused on
Linux security utilities and file analysis techniques.
The session helped me understand how command-line
tools can be used for security monitoring, integrity
verification, and sensitive information detection.

These concepts provided a useful foundation for
automated security analysis, secret detection,
and secure software development.
