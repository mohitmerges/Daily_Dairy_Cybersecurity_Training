
# Day 6 – TCP/IP Communication

**Date:** 29 June 2026  
**Domain:** Cybersecurity  
**Organization:** Novem Controls, Mohali

## Objective

To understand the TCP/IP communication model, packet
transmission, connection establishment, and security
risks associated with network communication.

## Topics Covered

- TCP/IP Architecture
- TCP Three-Way Handshake
- TCP Connection Termination
- Data Encapsulation and Decapsulation
- Packet Transmission
- ICMP Protocol
- Network Communication Security

## Concepts Learned

### 1. TCP/IP Architecture

TCP/IP stands for Transmission Control Protocol /
Internet Protocol. It is a collection of communication
protocols used for transferring data over networks.

| Layer | Function | Protocols |
|---|---|---|
| Application | Provides application-level services | HTTP, DNS, FTP |
| Transport | Manages end-to-end communication | TCP, UDP |
| Internet | Handles addressing and routing | IP, ICMP |
| Network Access | Handles local network transmission | Ethernet, Wi-Fi |

### 2. TCP Three-Way Handshake

TCP establishes a reliable connection between two
devices using a three-step process.

- **SYN:** The client sends a connection request.
- **SYN-ACK:** The server acknowledges the request.
- **ACK:** The client confirms the connection.

### Connection Establishment Diagram

```
Client                     Server
   |                          |
   |---------- SYN ---------->|
   |                          |
   |<------- SYN-ACK ---------|
   |                          |
   |---------- ACK ---------->|
   |                          |
   |  Connection Established  |
```

### 3. TCP Connection Termination

TCP connections are generally terminated using
FIN and ACK messages.

This process allows both communicating devices
to close their connections gracefully.

### 4. Data Encapsulation

Encapsulation is the process of adding protocol
control information to data as it passes through
different network layers.

```
Application Data
       |
       v
TCP Segment
       |
       v
IP Packet
       |
       v
Data Link Frame
       |
       v
Physical Bits
```

Decapsulation is the reverse process performed
at the receiving device.

### 5. ICMP Protocol

ICMP stands for Internet Control Message Protocol.

It is used for network diagnostics, error reporting,
and communication of network-related information.

The ping command uses ICMP echo request and reply
messages to check network reachability.

### 6. Network Communication Threats

Common threats associated with network communication
include:

- IP Spoofing
- Packet Sniffing
- SYN Flood Attacks
- Man-in-the-Middle Attacks
- Session Hijacking
- Denial of Service Attacks

### 7. Network Protection Techniques

- Using encrypted communication protocols.
- Configuring network firewalls.
- Monitoring suspicious network traffic.
- Disabling unnecessary network services.
- Using intrusion detection and prevention systems.
- Maintaining updated network infrastructure.

## Commands Studied

| Command | Purpose |
|---|---|
| ping | Tests network reachability |
| netstat -an | Displays network connections |
| ss -t | Displays TCP sockets |
| ip route | Displays the routing table |
| traceroute | Traces the network path |
| nslookup | Queries DNS records |

## Practical Activities

- Study of TCP/IP communication between devices.
- Understanding the TCP three-way handshake.
- Analysis of packet transmission through network layers.
- Study of network connectivity commands.
- Discussion of TCP/IP security vulnerabilities.
- Understanding secure network communication techniques.

## Learning Outcomes

- Understood the architecture of the TCP/IP model.
- Learned how TCP connections are established.
- Understood encapsulation and decapsulation.
- Learned the purpose of ICMP.
- Identified common network communication threats.
- Understood basic network protection mechanisms.

## Conclusion

The sixth day of industrial training focused on TCP/IP
communication and data transmission. The session helped
me understand how network connections are established,
how packets travel across networks, and how communication
protocols can be protected against cybersecurity threats.
