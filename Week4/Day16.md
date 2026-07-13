
# Day 16 – Introduction to Nmap

**Date:** 13 July 2026  
**Domain:** Cybersecurity  
**Organization:** Novem Controls, Mohali

## Objective

To understand the fundamentals of Nmap, network discovery,
port scanning, and its applications in cybersecurity
and vulnerability assessment.

## Topics Covered

- Introduction to Nmap
- Features of Nmap
- Installation of Nmap
- Network Discovery
- Basic Nmap Commands
- Port States
- Network Scanning Methodology
- Applications of Nmap in Cybersecurity

## Concepts Learned

### 1. Introduction to Nmap

Nmap stands for Network Mapper. It is an open-source
network scanning and security auditing tool used to
discover hosts, identify open ports, detect running
services, and analyze network infrastructure.

Nmap is widely used by network administrators and
cybersecurity professionals for authorized security
assessments.

### 2. Features of Nmap

- Network discovery.
- Host identification.
- Port scanning.
- Service version detection.
- Operating system detection.
- Network security auditing.
- Identification of exposed services.
- Security scan report generation.

### 3. Installation of Nmap

Nmap is available for Linux, Windows, and macOS.

Installation on Debian-based Linux distributions:

```bash
sudo apt update
sudo apt install nmap
```

Checking the installed version:

```bash
nmap --version
```

Displaying available commands and options:

```bash
nmap --help
```

### 4. Basic Nmap Commands

The following examples use the local computer or an
authorized laboratory network.

| Command | Purpose |
|---|---|
| nmap localhost | Scans the local computer |
| nmap -sn localhost | Performs host discovery |
| nmap -p 80 localhost | Scans a specific port |
| nmap -p 22,80,443 localhost | Scans selected ports |
| nmap -v localhost | Displays detailed scan information |
| nmap --version | Displays the installed version |
| nmap --help | Displays available scanning options |

### 5. Host Discovery

Host discovery is the process of identifying active
devices within a network.

Example:

```bash
nmap -sn 127.0.0.1
```

The -sn option performs host discovery without
conducting a port scan.

### 6. Port Scanning

Port scanning is the process of examining network
ports to determine their availability and identify
services running on a computer system.

Example:

```bash
nmap localhost
```

Scanning selected ports:

```bash
nmap -p 22,80,443 localhost
```

Port scanning helps identify unnecessary or
unexpectedly exposed network services.

### 7. Nmap Port States

Nmap classifies scanned ports into different states.

| Port State | Description |
|---|---|
| Open | A service is accepting connections or packets |
| Closed | The port is reachable but no service is listening |
| Filtered | Packet filtering prevents Nmap from determining the port state |
| Unfiltered | The port is accessible but its open or closed state is uncertain |
| Open-Filtered | Nmap cannot determine whether the port is open or filtered |
| Closed-Filtered | Nmap cannot determine whether the port is closed or filtered |

### 8. Example Scan Output

```text
PORT     STATE     SERVICE
22/tcp   open      ssh
23/tcp   closed    telnet
80/tcp   open      http
443/tcp  open      https
```

The above output is an illustrative example
showing different port states and associated
network services.

An open port does not necessarily indicate a
vulnerability. Further analysis is required
to determine the actual security risk.

### 9. Nmap Scanning Workflow

```text
Define Authorized Scope
          |
          v
Identify Target Hosts
          |
          v
Perform Host Discovery
          |
          v
Conduct Port Scanning
          |
          v
Identify Running Services
          |
          v
Analyze Security Risks
          |
          v
Document Security Findings
```

### 10. Applications of Nmap

Nmap is commonly used for:

- Network inventory management.
- Identification of active devices.
- Detection of unnecessary open ports.
- Network security auditing.
- Service identification.
- Firewall configuration verification.
- Vulnerability assessment.
- Network troubleshooting.

### 11. Security and Ethical Considerations

- Perform scanning only on authorized systems.
- Define the scope before conducting security assessments.
- Avoid disrupting production network services.
- Protect collected network information.
- Report identified security weaknesses responsibly.
- Follow organizational security policies.

## Practical Activities

- Study of Nmap installation and configuration.
- Exploring available Nmap commands.
- Understanding basic host discovery techniques.
- Studying local system port scanning.
- Identification of common network services.
- Understanding different port states.
- Analysis of sample network scan results.
- Understanding ethical network scanning practices.

## Tools and Utilities Studied

- Nmap
- Linux Terminal
- Bash Shell
- Ping
- Netstat
- SS

## Learning Outcomes

- Understood the fundamentals of Nmap.
- Learned the features and applications of Nmap.
- Understood basic network scanning commands.
- Learned host discovery and port scanning concepts.
- Identified different network port states.
- Understood how to interpret basic scan results.
- Developed knowledge of network security auditing.
- Understood ethical considerations in network scanning.

## Conclusion

The sixteenth day of industrial training focused on
Nmap and network scanning fundamentals.

The session helped me understand how network scanning
tools identify active systems, open ports, and
available network services.

These concepts provided a foundation for advanced
port scanning, service detection, vulnerability
assessment, and automated security analysis.
