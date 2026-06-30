
# Day 7 – Network Troubleshooting

**Date:** 30 June 2026  
**Domain:** Cybersecurity  
**Organization:** Novem Controls, Mohali

## Objective

To understand network troubleshooting techniques,
identify common network connectivity problems, and
learn diagnostic commands used in cybersecurity.

## Topics Covered

- Introduction to Network Troubleshooting
- Common Network Problems
- Network Diagnostic Commands
- DNS Troubleshooting
- Network Connectivity Testing
- Packet Loss and Latency
- Network Traffic Monitoring

## Concepts Learned

### 1. Network Troubleshooting

Network troubleshooting is the systematic process
of identifying, diagnosing, and resolving problems
that affect network connectivity and performance.

### 2. Common Network Problems

- Internet connectivity failure.
- Incorrect IP address configuration.
- DNS resolution failure.
- IP address conflicts.
- Packet loss.
- High network latency.
- Firewall restrictions.
- Network hardware failure.

### 3. Network Diagnostic Commands

| Command | Purpose |
|---|---|
| ping | Tests network reachability |
| ipconfig | Displays Windows network configuration |
| ifconfig | Displays network interface configuration |
| ip addr | Displays Linux IP configuration |
| tracert | Traces network paths in Windows |
| traceroute | Traces network paths in Linux |
| nslookup | Queries DNS information |
| netstat | Displays active network connections |
| arp -a | Displays the ARP cache |
| hostname | Displays the system hostname |

### 4. Ping Command

The ping command checks whether a destination
device is reachable over a network.

Example:

```bash
ping 8.8.8.8
```

It provides information about response time,
network reachability, and packet loss.

### 5. Traceroute

Traceroute identifies the path followed by packets
from a source device to a destination.

Windows:

```bash
tracert google.com
```

Linux:

```bash
traceroute google.com
```

### 6. DNS Troubleshooting

DNS troubleshooting involves identifying problems
related to domain name resolution.

Example:

```bash
nslookup google.com
```

This command queries DNS records associated
with the specified domain.

### 7. Packet Loss and Latency

- **Packet Loss:** Occurs when transmitted data
  packets fail to reach their destination.

- **Latency:** The time required for data to travel
  between network devices.

High latency and packet loss can negatively affect
network performance and communication.

### 8. Network Troubleshooting Methodology

```text
Identify the Problem
        |
        v
Check Physical Connectivity
        |
        v
Verify IP Configuration
        |
        v
Test Network Connectivity
        |
        v
Identify the Root Cause
        |
        v
Apply the Solution
        |
        v
Verify Network Functionality
```

### 9. Importance in Cybersecurity

Network troubleshooting helps security professionals
identify abnormal network behavior, suspicious
connections, unauthorized services, and potential
security incidents.

## Practical Activities

- Study of basic network diagnostic commands.
- Checking network interface configurations.
- Testing connectivity using the ping command.
- Understanding network paths using traceroute.
- Examining DNS resolution using nslookup.
- Analysis of common network connectivity problems.
- Understanding packet loss and response time.

## Tools and Utilities

- Windows Command Prompt
- Linux Terminal
- Ping
- Traceroute
- Nslookup
- Netstat

## Learning Outcomes

- Understood network troubleshooting methodology.
- Learned common network diagnostic commands.
- Identified basic network connectivity issues.
- Understood packet loss and network latency.
- Learned how DNS-related problems can be diagnosed.
- Understood the importance of network monitoring
  in cybersecurity.

## Conclusion

The seventh day of industrial training focused on
network troubleshooting and diagnostic techniques.
The session provided knowledge of identifying network
problems, analyzing connectivity, and understanding
network behavior using command-line utilities.
These skills are essential for network administration
and cybersecurity assessments.
