
# Day 18 – Service and Operating System Detection

**Date:** 15 July 2026  
**Domain:** Cybersecurity  
**Organization:** Novem Controls, Mohali

## Objective

To understand service version detection, operating
system identification, network fingerprinting, and
their importance in authorized cybersecurity assessments.

## Topics Covered

- Introduction to Service Detection
- Service Version Detection using Nmap
- Operating System Detection
- Network Fingerprinting
- Banner Grabbing
- Service Identification
- Security Risks of Outdated Services
- Analysis of Scan Results

## Concepts Learned

### 1. Service Detection

Service detection is the process of identifying
applications and network services running on
open ports of a computer system.

It helps security professionals understand the
available services and identify potentially
insecure software configurations.

### 2. Service Version Detection

Nmap provides the -sV option to identify running
services and their software versions.

Example on a local system:

```bash
nmap -sV localhost
```

Scanning selected services:

```bash
nmap -sV -p 22,80,443 localhost
```

Service version detection may provide information
such as:

- Service name.
- Software version.
- Communication protocol.
- Application information.
- Service configuration details.

### 3. Sample Service Detection Output

```text
PORT    STATE   SERVICE   VERSION
22/tcp  open    ssh       OpenSSH 9.6
80/tcp  open    http      Apache httpd 2.4
443/tcp open    https     nginx
```

The above output is an illustrative example
of service version detection.

The identified versions can assist in reviewing
software updates and known security issues.

### 4. Operating System Detection

Operating system detection identifies the probable
operating system running on a target computer.

Nmap analyzes network responses and compares
their characteristics with known operating
system fingerprints.

Example:

```bash
sudo nmap -O localhost
```

Operating system detection may provide information
about:

- Operating system family.
- Possible operating system version.
- Device type.
- Network stack characteristics.

The accuracy of detection depends on network
conditions and available responses.

### 5. Network Fingerprinting

Network fingerprinting is a technique used to
identify system characteristics by analyzing
network communication patterns.

Common characteristics include:

- TCP response behavior.
- Packet header information.
- TCP window size.
- Protocol implementation.
- Service response patterns.

Fingerprinting assists in identifying devices
and understanding network infrastructure.

### 6. Banner Grabbing

Banner grabbing is the process of examining
information provided by a network service
during communication.

Service banners may reveal:

- Application names.
- Software versions.
- Server information.
- Supported protocols.
- Configuration details.

Example using a local web server:

```bash
curl -I http://localhost
```

Unnecessary information in service banners
may increase information exposure.

### 7. Important Nmap Options

| Command | Purpose |
|---|---|
| nmap -sV localhost | Detects service versions |
| sudo nmap -O localhost | Attempts OS detection |
| nmap -sV -p 80 localhost | Detects the service on port 80 |
| nmap -v localhost | Displays verbose scan information |
| nmap -sV -oN report.txt localhost | Saves scan results to a text file |

### 8. Service Detection Workflow

```text
Define Authorized Scope
          |
          v
Identify Active System
          |
          v
Discover Open Ports
          |
          v
Identify Running Services
          |
          v
Detect Software Versions
          |
          v
Analyze Security Risks
          |
          v
Generate Security Report
```

### 9. Security Risks of Outdated Services

Outdated software and insecure services may
introduce security weaknesses.

Potential risks include:

- Unpatched software vulnerabilities.
- Unauthorized access.
- Exposure of sensitive information.
- Insecure communication protocols.
- Unsupported software versions.
- Weak authentication mechanisms.
- Misconfigured network services.

Service version information alone does not
confirm that a vulnerability exists.

Further verification is necessary before
classifying a service as vulnerable.

### 10. Information Exposure

Applications and network services may unintentionally
reveal sensitive technical information.

Examples include:

- Internal software versions.
- Server configuration details.
- Internal hostnames.
- Application metadata.
- Debugging information.
- Exposed configuration values.

Reducing unnecessary information exposure
helps improve organizational security.

### 11. Defensive Security Measures

- Keep operating systems updated.
- Install security patches regularly.
- Disable unnecessary network services.
- Restrict access to internal applications.
- Minimize unnecessary information in service banners.
- Configure appropriate firewall rules.
- Regularly perform authorized security audits.
- Protect confidential configuration information.

## Practical Activities

- Study of Nmap service detection commands.
- Understanding software version identification.
- Exploring operating system detection techniques.
- Studying network fingerprinting concepts.
- Understanding service banners.
- Analysis of illustrative service detection results.
- Identifying risks associated with outdated software.
- Understanding security report generation.

## Tools and Utilities Studied

- Nmap
- Linux Terminal
- Curl
- Netstat
- SS
- Bash Shell

## Learning Outcomes

- Understood the fundamentals of service detection.
- Learned Nmap service version detection commands.
- Understood operating system detection techniques.
- Developed knowledge of network fingerprinting.
- Understood the concept of banner grabbing.
- Identified security risks associated with outdated
  network services.
- Learned the importance of reducing unnecessary
  information exposure.
- Understood basic security scan reporting.

## Conclusion

The eighteenth day of industrial training focused
on service version detection, operating system
identification, and network fingerprinting.

The session helped me understand how security
tools identify running applications, software
versions, and system characteristics.

These concepts provided a foundation for vulnerability
assessment, automated security scanning, information
exposure detection, and security report generation.
