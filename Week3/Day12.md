
# Day 12 – Networking and Firewalls

**Date:** 7 July 2026  
**Domain:** Cybersecurity  
**Organization:** Novem Controls, Mohali

## Objective

To understand network security mechanisms, firewall
architecture, traffic filtering, and techniques used
to prevent unauthorized network access.

## Topics Covered

- Introduction to Network Security
- Introduction to Firewalls
- Types of Firewalls
- Incoming and Outgoing Traffic
- Firewall Rules
- Linux Firewall Utilities
- UFW and Iptables
- Network Security Best Practices

## Concepts Learned

### 1. Network Security

Network security involves protecting computer networks,
connected devices, and transmitted information against
unauthorized access, misuse, and cyberattacks.

### 2. Firewall

A firewall is a hardware or software-based security
mechanism that monitors and controls incoming and
outgoing network traffic according to predefined rules.

### Firewall Architecture

```text
       Internet
           |
           v
   +---------------+
   |   Firewall    |
   | Traffic Filter |
   +---------------+
           |
           v
    Internal Network
           |
   +-------+-------+
   |       |       |
 Client  Server  Database
```

### 3. Types of Firewalls

| Firewall Type | Description |
|---|---|
| Packet Filtering Firewall | Filters packets using IP addresses, ports and protocols |
| Stateful Firewall | Tracks the state of network connections |
| Proxy Firewall | Acts as an intermediary between communicating systems |
| Application Firewall | Filters application-level traffic |
| Next-Generation Firewall | Provides advanced traffic inspection and threat prevention |
| Host-Based Firewall | Protects an individual computer system |
| Network-Based Firewall | Protects an entire network |

### 4. Incoming and Outgoing Traffic

- **Incoming Traffic:** Data entering a computer
  system or network from external sources.

- **Outgoing Traffic:** Data leaving a computer
  system or network towards other destinations.

Firewalls can monitor and filter both types of traffic.

### 5. Firewall Rules

Firewall rules determine whether network traffic
should be permitted, rejected, or silently dropped.

Rules can be defined according to:

- Source IP address.
- Destination IP address.
- Source and destination ports.
- Network protocols.
- Direction of traffic.
- Connection state.

### 6. UFW (Uncomplicated Firewall)

UFW is a Linux firewall management utility that
simplifies firewall configuration.

Checking firewall status:

```bash
sudo ufw status
```

Enabling the firewall:

```bash
sudo ufw enable
```

Allowing HTTPS traffic:

```bash
sudo ufw allow 443/tcp
```

Blocking Telnet traffic:

```bash
sudo ufw deny 23/tcp
```

Displaying numbered firewall rules:

```bash
sudo ufw status numbered
```

Firewall configuration should be tested in an
authorized laboratory environment to avoid
interrupting essential network services.

### 7. Iptables

Iptables is a Linux command-line utility used
to configure packet filtering rules.

Common firewall chains include:

| Chain | Purpose |
|---|---|
| INPUT | Handles incoming packets |
| OUTPUT | Handles outgoing packets |
| FORWARD | Handles packets routed through the system |

Common firewall actions include:

- ACCEPT: Permits network traffic.
- DROP: Silently discards network traffic.
- REJECT: Blocks traffic and returns an error response.

Displaying existing firewall rules:

```bash
sudo iptables -L
```

### 8. Firewall Limitations

Although firewalls provide an important security
layer, they cannot independently prevent every
type of cybersecurity threat.

Some limitations include:

- Insider threats.
- Social engineering attacks.
- Accidental credential exposure.
- Malicious activity through permitted services.
- Security risks caused by incorrect configurations.
- Sensitive information stored inside application files.

### 9. Network Security Best Practices

- Block unnecessary network ports.
- Disable unused network services.
- Regularly review firewall configurations.
- Use encrypted communication protocols.
- Monitor suspicious network connections.
- Apply the principle of least privilege.
- Keep operating systems and applications updated.
- Protect sensitive information and credentials.

## Practical Activities

- Study of firewall architecture and working.
- Understanding different types of firewalls.
- Examination of incoming and outgoing traffic.
- Study of Linux firewall configuration commands.
- Understanding traffic filtering rules.
- Identification of risks associated with open ports.
- Discussion of firewall limitations and network protection.

## Tools and Utilities Studied

- Linux Terminal
- UFW
- Iptables
- Netstat
- SS
- Ping

## Learning Outcomes

- Understood the fundamentals of network security.
- Learned the working and different types of firewalls.
- Understood incoming and outgoing network traffic.
- Learned basic firewall configuration commands.
- Understood packet filtering and firewall rules.
- Identified the limitations of firewall protection.
- Developed knowledge of network security practices.

## Conclusion

The twelfth day of industrial training focused on
network security and firewall mechanisms. The session
helped me understand how network traffic can be
controlled through security policies and filtering rules.

It also highlighted the importance of combining
network protection with application security and
sensitive data protection to establish a stronger
cybersecurity environment.

