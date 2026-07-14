
# Day 17 – Port Scanning Techniques

**Date:** 14 July 2026  
**Domain:** Cybersecurity  
**Organization:** Novem Controls, Mohali

## Objective

To understand different port scanning techniques,
their working principles, and their applications
in authorized network security assessments.

## Topics Covered

- Introduction to Port Scanning
- TCP Connect Scan
- TCP SYN Scan
- UDP Scan
- Selective Port Scanning
- Port State Analysis
- Firewall Filtering
- Security Risks Associated with Open Ports

## Concepts Learned

### 1. Port Scanning

Port scanning is a technique used to examine
network ports and identify available services
on a computer system.

It helps security professionals understand the
network attack surface and identify unnecessary
or insecure services.

### 2. TCP Connect Scan

A TCP Connect Scan establishes a complete TCP
connection with the destination port.

It uses the standard TCP three-way handshake
to determine whether a port is open or closed.

Example on the local system:

```bash
nmap -sT localhost
```

Characteristics:

- Establishes a complete TCP connection.
- Does not normally require root privileges.
- Provides reliable port state information.
- Can be recorded in system and application logs.

### 3. TCP SYN Scan

A TCP SYN Scan examines port availability using
TCP SYN packets without completing the standard
three-way handshake.

Example in an authorized laboratory environment:

```bash
sudo nmap -sS localhost
```

Characteristics:

- Uses TCP SYN packets.
- Generally requires elevated privileges.
- Identifies open, closed, and filtered ports.
- Can be detected by network monitoring systems.

### 4. UDP Scan

A UDP Scan identifies services that communicate
using the User Datagram Protocol.

Example:

```bash
sudo nmap -sU -p 53,67,123 localhost
```

Common UDP services include:

- DNS.
- DHCP.
- SNMP.
- NTP.

UDP scanning may require more time because
some UDP services do not respond to empty
or unexpected packets.

### 5. Comparison of Scanning Techniques

| Scan Type | Protocol | Description |
|---|---|---|
| TCP Connect | TCP | Establishes a complete connection |
| TCP SYN | TCP | Examines responses to SYN packets |
| UDP Scan | UDP | Identifies UDP-based services |
| Host Discovery | IP/ICMP/TCP | Identifies reachable hosts |

### 6. Selective Port Scanning

Selective port scanning examines specific ports
instead of scanning a large number of ports.

Scanning a single port:

```bash
nmap -p 80 localhost
```

Scanning multiple ports:

```bash
nmap -p 22,80,443 localhost
```

Scanning a selected port range:

```bash
nmap -p 1-100 localhost
```

Selective scanning helps reduce unnecessary
network traffic during security assessments.

### 7. Port State Analysis

| Port State | Description |
|---|---|
| Open | A service is accepting connections or packets |
| Closed | No service is listening on the port |
| Filtered | Network filtering prevents state determination |
| Open-Filtered | The scanner cannot distinguish between open and filtered |
| Unfiltered | The port is reachable but its exact state is uncertain |

### 8. Sample Scan Results

```text
PORT      STATE      SERVICE
22/tcp    open       ssh
23/tcp    closed     telnet
80/tcp    open       http
443/tcp   filtered   https
3306/tcp  closed     mysql
```

This is an illustrative scan result used to
understand port states and service identification.

Open ports should be investigated to determine
whether the associated services are necessary
and securely configured.

### 9. Firewall Filtering

Firewalls control network communication based
on predefined security policies.

During port scanning, firewall rules may prevent
the scanner from determining whether a particular
port is open or closed.

Filtered ports may indicate the presence of
firewalls or other network filtering mechanisms.

### 10. Security Risks Associated with Open Ports

Unnecessary open ports may increase the attack
surface of a computer system.

Potential security risks include:

- Unauthorized remote access.
- Exposure of internal services.
- Insecure network configurations.
- Unencrypted communication.
- Exposure of outdated applications.
- Unauthorized database access.
- Increased vulnerability to cyberattacks.

An open port alone does not confirm the presence
of a security vulnerability.

### 11. Port Scanning Methodology

```text
Define Authorized Scope
          |
          v
Identify Target System
          |
          v
Select Scanning Technique
          |
          v
Perform Port Scanning
          |
          v
Analyze Port States
          |
          v
Identify Exposed Services
          |
          v
Document Security Findings
```

### 12. Defensive Security Measures

- Close unnecessary network ports.
- Disable unused network services.
- Configure appropriate firewall rules.
- Regularly update running services.
- Monitor suspicious network traffic.
- Restrict access to sensitive services.
- Use secure communication protocols.
- Perform regular authorized security audits.

## Practical Activities

- Study of different port scanning techniques.
- Understanding TCP Connect and TCP SYN scans.
- Exploring UDP scanning concepts.
- Studying selective port scanning commands.
- Understanding firewall-filtered ports.
- Analysis of illustrative Nmap scan results.
- Identification of security risks associated
  with exposed network services.
- Understanding defensive security measures.

## Tools and Utilities Studied

- Nmap
- Linux Terminal
- Bash Shell
- Netstat
- SS
- UFW Firewall

## Learning Outcomes

- Understood the fundamentals of port scanning.
- Learned different network scanning techniques.
- Understood TCP and UDP scanning mechanisms.
- Learned selective port scanning commands.
- Developed knowledge of port state analysis.
- Understood the effects of firewall filtering.
- Identified security risks associated with
  unnecessary open ports.
- Learned defensive network security practices.

## Conclusion

The seventeenth day of industrial training focused
on different port scanning techniques and their
applications in network security assessments.

The session helped me understand how network
scanners identify available services, analyze
port states, and recognize potentially insecure
network configurations.

These concepts provided a foundation for service
version detection, operating system identification,
vulnerability assessment, and security reporting.
