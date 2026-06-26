
# Day 5 – IP Addressing and Ports

**Date:** 26 June 2026  
**Domain:** Cybersecurity  
**Organization:** Novem Controls, Mohali

## Objective

To understand IP addressing, subnet masks, port numbers,
and their importance in network communication and
cybersecurity.

## Topics Covered

- Introduction to IP Addressing
- IPv4 and IPv6
- Classes of IP Addresses
- Public and Private IP Addresses
- Static and Dynamic IP Addresses
- Subnet Masks
- Network Ports
- Common Port Numbers
- Network Security

## Concepts Learned

### 1. IP Addressing

An IP address is a logical address assigned to a device
or network interface for identification and communication
over a network.

### 2. IPv4 and IPv6

| IPv4 | IPv6 |
|---|---|
| 32-bit address | 128-bit address |
| Decimal representation | Hexadecimal representation |
| Approximately 4.3 billion addresses | Much larger address space |
| Example: 192.168.1.1 | Example: 2001:db8::1 |

### 3. Classes of IP Addresses

Traditional IPv4 classful addressing is divided into
five classes.

| Class | First Octet Range | Purpose |
|---|---|---|
| A | 1–126 | Large networks |
| B | 128–191 | Medium-sized networks |
| C | 192–223 | Small networks |
| D | 224–239 | Multicasting |
| E | 240–255 | Reserved and experimental purposes |

Modern networks primarily use classless addressing (CIDR).

### 4. Public and Private IP Addresses

- **Public IP Address:** A globally routable IP address.
- **Private IP Address:** An address used within private
  networks that is not directly routable on the public internet.

Private IPv4 address ranges:

- 10.0.0.0 – 10.255.255.255
- 172.16.0.0 – 172.31.255.255
- 192.168.0.0 – 192.168.255.255

### 5. Static and Dynamic IP Addresses

- **Static IP:** A fixed IP address that remains unchanged
  unless manually or administratively modified.
- **Dynamic IP:** An IP address automatically assigned,
  typically by a DHCP server.

### 6. Subnet Mask

A subnet mask separates the network portion and host
portion of an IPv4 address.

Example:

- IP Address: 192.168.1.10
- Subnet Mask: 255.255.255.0
- Network Address: 192.168.1.0
- CIDR Notation: 192.168.1.10/24

### 7. Network Ports

A port is a logical communication endpoint used by
network protocols to identify specific applications
and services.

Port numbers range from 0 to 65535.

| Port Range | Category |
|---|---|
| 0–1023 | Well-known ports |
| 1024–49151 | Registered ports |
| 49152–65535 | Dynamic or private ports |

### 8. Common Port Numbers

| Port | Protocol | Purpose |
|---|---|---|
| 20/21 | FTP | File transfer |
| 22 | SSH | Secure remote access |
| 23 | Telnet | Unencrypted remote access |
| 25 | SMTP | Email transmission |
| 53 | DNS | Domain name resolution |
| 67/68 | DHCP | Automatic IP configuration |
| 80 | HTTP | Web communication |
| 110 | POP3 | Email retrieval |
| 143 | IMAP | Email access |
| 443 | HTTPS | Secure web communication |
| 3306 | MySQL | Database communication |
| 3389 | RDP | Remote desktop access |

### 9. Importance of Ports in Cybersecurity

Unnecessary open ports can increase the attack surface
of a computer system.

Monitoring network ports and disabling unnecessary
services helps reduce security risks and prevent
unauthorized access.

## Commands Studied

| Command | Purpose |
|---|---|
| ipconfig | Displays Windows IP configuration |
| ip addr | Displays Linux IP configuration |
| hostname | Displays the system hostname |
| netstat -an | Displays network connections and ports |
| ss -tuln | Displays listening TCP and UDP sockets |
| ping | Checks network reachability |

## Practical Activities

- Identification of public and private IP addresses.
- Understanding IPv4 address classes and subnet masks.
- Study of common network ports and their services.
- Examination of local network configuration.
- Understanding security risks associated with open ports.
- Discussion of unnecessary network services.

## Learning Outcomes

- Understood the concepts of IPv4 and IPv6.
- Learned different types of IP addresses.
- Understood subnet masks and network addressing.
- Identified common port numbers and associated services.
- Learned the importance of port monitoring in cybersecurity.
- Developed foundational knowledge for network scanning.

## Conclusion

The fifth day of industrial training focused on IP
addressing, subnetting, and network ports. These concepts
provided essential knowledge for understanding network
communication, identifying exposed services, and learning
network security assessment techniques.
