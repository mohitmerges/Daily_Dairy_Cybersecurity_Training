
# Day 15 – Network Reconnaissance

**Date:** 10 July 2026  
**Domain:** Cybersecurity  
**Organization:** Novem Controls, Mohali

## Objective

To understand network reconnaissance, information
gathering techniques, host discovery, and their
importance in cybersecurity assessments.

## Topics Covered

- Introduction to Network Reconnaissance
- Active and Passive Reconnaissance
- Information Gathering
- Open Source Intelligence (OSINT)
- Host Discovery
- DNS Information Gathering
- Network Enumeration
- Reconnaissance Tools
- Countermeasures Against Reconnaissance

## Concepts Learned

### 1. Network Reconnaissance

Network reconnaissance is the process of collecting
information about a network, its devices, services,
and infrastructure before performing a security
assessment.

It helps security professionals understand the
network environment and identify potential
security weaknesses.

### 2. Types of Reconnaissance

| Active Reconnaissance | Passive Reconnaissance |
|---|---|
| Directly interacts with the target | Collects information without directly interacting with the target |
| Generates network traffic | Generally generates no direct target traffic |
| Can be detected by monitoring systems | Relatively difficult for the target to detect |
| Includes host discovery and port scanning | Includes publicly available information gathering |

Active reconnaissance should only be performed
on authorized systems and networks.

### 3. Information Gathering

Information gathering involves collecting relevant
details about a system or network.

Common information includes:

- IP addresses.
- Domain names.
- Network topology.
- Operating systems.
- Running services.
- Open ports.
- Publicly available information.
- Exposed configuration details.

### 4. Open Source Intelligence (OSINT)

OSINT stands for Open Source Intelligence.

It involves collecting and analyzing information
from publicly available sources.

Common sources include:

- Public websites.
- Search engines.
- Public GitHub repositories.
- Domain registration records.
- Public technical documentation.
- Publicly available documents.

OSINT is useful for identifying information
exposure and potential organizational security risks.

### 5. Host Discovery

Host discovery is the process of identifying
active devices within a network.

It helps determine which systems are available
for authorized security assessment.

Example using a local laboratory system:

```bash
ping 192.168.1.1
```

Displaying locally discovered network neighbors:

```bash
ip neigh
```

Displaying the ARP cache:

```bash
arp -a
```

### 6. DNS Information Gathering

DNS information gathering helps identify domain
names, IP addresses, and associated DNS records.

| Record | Purpose |
|---|---|
| A | Maps a domain to an IPv4 address |
| AAAA | Maps a domain to an IPv6 address |
| MX | Identifies mail servers |
| NS | Identifies authoritative name servers |
| TXT | Stores text-based information |
| CNAME | Defines an alias for another domain |

Example commands:

```bash
nslookup example.com
dig example.com
dig example.com MX
```

### 7. WHOIS

WHOIS is a protocol and query service used to
retrieve publicly available domain registration
information.

Depending on the registry and privacy settings,
it may provide information such as:

- Domain registration date.
- Domain expiration date.
- Registrar information.
- Name server information.
- Domain registration status.

Example:

```bash
whois example.com
```

### 8. Network Enumeration

Network enumeration involves collecting detailed
information about discovered systems and their
available resources during an authorized assessment.

It may include identifying:

- Active hosts.
- Available network services.
- Shared resources.
- Service configurations.
- Network infrastructure.

### 9. Reconnaissance Tools

| Tool | Purpose |
|---|---|
| Ping | Checks host reachability |
| ARP | Displays IPv4-to-MAC address mappings |
| Nslookup | Retrieves DNS information |
| Dig | Performs detailed DNS queries |
| Whois | Retrieves domain registration information |
| Traceroute | Identifies network paths |
| Nmap | Performs authorized network discovery and scanning |
| Wireshark | Captures and analyzes network traffic |

### 10. Reconnaissance Workflow

```text
Define Authorized Scope
          |
          v
Collect Public Information
          |
          v
Identify Network Infrastructure
          |
          v
Perform Authorized Host Discovery
          |
          v
Analyze Collected Information
          |
          v
Identify Potential Security Risks
          |
          v
Document Security Findings
```

### 11. Information Exposure in Public Repositories

Publicly accessible software repositories may
accidentally expose sensitive information.

Common examples include:

- Hardcoded passwords.
- API keys.
- Access tokens.
- Database connection strings.
- Private configuration files.
- Internal application details.
- Sensitive document metadata.

Identifying such exposures within authorized
repositories helps organizations reduce security
risks and prevent accidental data leakage.

### 12. Countermeasures Against Reconnaissance

- Disable unnecessary network services.
- Restrict access to internal resources.
- Configure appropriate firewall rules.
- Monitor suspicious network activities.
- Avoid publishing sensitive information.
- Remove exposed credentials from source code.
- Regularly audit public project repositories.
- Apply appropriate access control mechanisms.
- Conduct authorized security assessments.

## Practical Activities

- Study of active and passive reconnaissance.
- Understanding network information gathering.
- Exploring basic host discovery commands.
- Studying DNS records using diagnostic utilities.
- Understanding publicly available domain information.
- Exploring network enumeration concepts.
- Studying information exposure in public repositories.
- Understanding defensive reconnaissance countermeasures.

## Tools and Utilities Studied

- Linux Terminal
- Ping
- ARP
- Nslookup
- Dig
- Whois
- Traceroute
- Nmap

## Learning Outcomes

- Understood the fundamentals of reconnaissance.
- Learned the difference between active and passive
  reconnaissance.
- Understood information gathering techniques.
- Learned basic host discovery methods.
- Developed knowledge of DNS and domain information.
- Understood the fundamentals of network enumeration.
- Identified risks associated with public information
  exposure.
- Learned defensive measures against reconnaissance.

## Conclusion

The fifteenth day of industrial training focused
on network reconnaissance and information gathering
techniques.

The session helped me understand how cybersecurity
professionals collect and analyze information
during authorized security assessments.

The concepts of publicly exposed information,
sensitive credentials, and insecure configurations
also provided a foundation for understanding
automated secret detection and data leakage
prevention systems.
