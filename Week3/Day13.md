
# Day 13 – Process and Service Monitoring

**Date:** 8 July 2026  
**Domain:** Cybersecurity  
**Organization:** Novem Controls, Mohali

## Objective

To understand Linux process management, system services,
resource monitoring, and techniques used to identify
suspicious processes and unauthorized system activities.

## Topics Covered

- Introduction to Linux Processes
- Process Identification
- Types of Processes
- Process Management Commands
- CPU and Memory Monitoring
- Linux System Services
- Systemctl Command
- Suspicious Process Identification
- Process Monitoring in Cybersecurity

## Concepts Learned

### 1. Linux Processes

A process is an instance of a program that is currently
being executed by the operating system.

Each process has a unique Process Identifier (PID)
that allows the operating system to identify and
manage it.

### 2. Process Attributes

| Attribute | Description |
|---|---|
| PID | Unique Process Identifier |
| PPID | Parent Process Identifier |
| UID | User Identifier |
| CPU | Processor utilization |
| MEM | Memory utilization |
| STAT | Current process state |
| COMMAND | Command associated with the process |

### 3. Types of Processes

- **Foreground Process:** Runs directly in the terminal
  and may require user interaction.

- **Background Process:** Runs without continuously
  occupying the terminal.

- **Daemon Process:** Runs in the background to provide
  system or application services.

- **Zombie Process:** A terminated process whose exit
  status has not yet been collected by its parent.

### 4. Process Management Commands

| Command | Purpose |
|---|---|
| ps | Displays running processes |
| ps aux | Displays detailed process information |
| top | Provides real-time process monitoring |
| htop | Provides interactive process monitoring |
| pstree | Displays processes in a tree structure |
| pgrep | Searches processes by name |
| kill | Sends a signal to a process |
| jobs | Displays shell background jobs |

Displaying active processes:

```bash
ps aux
```

Monitoring processes in real time:

```bash
top
```

Displaying the process hierarchy:

```bash
pstree
```

Searching for a specific process:

```bash
pgrep firefox
```

### 5. Process Termination

The kill command sends a signal to a process
using its process identifier.

```bash
kill 1234
```

The above command sends a termination signal
to the process with PID 1234.

Processes should be identified carefully before
termination to avoid interrupting essential services.

### 6. CPU and Memory Monitoring

System resource monitoring helps identify excessive
CPU usage, abnormal memory consumption, and
performance-related problems.

| Command | Purpose |
|---|---|
| top | Monitors CPU and memory utilization |
| free -h | Displays available and used memory |
| uptime | Displays system uptime and load average |
| vmstat | Displays system resource statistics |
| df -h | Displays disk space utilization |
| du -sh | Displays file or directory size |

Examples:

```bash
free -h
uptime
df -h
```

### 7. Linux System Services

System services are programs that generally run
in the background and provide specific functionality
to the operating system or network.

Examples include:

- SSH service.
- Web server service.
- Database service.
- Network management service.
- System logging service.
- Scheduled task service.

### 8. Systemctl Command

Systemctl is used to manage system services on
Linux distributions that use systemd.

| Command | Purpose |
|---|---|
| systemctl status | Displays system status |
| systemctl start | Starts a service |
| systemctl stop | Stops a service |
| systemctl restart | Restarts a service |
| systemctl enable | Configures a service to start automatically |
| systemctl disable | Disables automatic service startup |

Displaying running services:

```bash
systemctl list-units --type=service --state=running
```

Checking a service status:

```bash
systemctl status ssh
```

Displaying failed services:

```bash
systemctl --failed
```

### 9. Suspicious Process Identification

Suspicious processes may indicate malware infection,
unauthorized software execution, or compromised systems.

Common warning signs include:

- Unexpectedly high CPU utilization.
- Abnormal memory consumption.
- Unknown process names.
- Unexpected network connections.
- Unnecessary processes running with root privileges.
- Unauthorized background services.
- Unusual executable file locations.

These indicators require further investigation
before classifying a process as malicious.

### 10. Importance in Cybersecurity

Process and service monitoring helps cybersecurity
professionals identify abnormal system behavior
and detect potential security incidents.

It is useful for:

- Malware detection.
- Incident investigation.
- Unauthorized service identification.
- System performance analysis.
- Resource usage monitoring.
- Security auditing.
- Identification of compromised applications.

## Practical Activities

- Study of Linux process management.
- Viewing active processes using ps.
- Understanding real-time monitoring using top.
- Examining CPU and memory utilization.
- Understanding process hierarchy.
- Checking running and failed system services.
- Identifying potentially suspicious process behavior.
- Understanding security risks associated with
  unnecessary background services.

## Tools and Utilities Studied

- Linux Terminal
- Bash Shell
- PS
- Top
- Htop
- Pstree
- Systemctl
- Vmstat
- Free

## Learning Outcomes

- Understood Linux processes and their attributes.
- Learned different types of processes.
- Understood process management commands.
- Learned CPU and memory monitoring techniques.
- Understood Linux system services.
- Learned basic service management using systemctl.
- Identified indicators of suspicious system activity.
- Understood the importance of continuous system
  monitoring in cybersecurity.

## Conclusion

The thirteenth day of industrial training focused
on Linux process management and service monitoring.
The session helped me understand how operating
systems manage running applications, background
services, and system resources.

These concepts are essential for detecting abnormal
system behavior, investigating security incidents,
and maintaining a secure computing environment.
