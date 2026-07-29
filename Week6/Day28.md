
# Day 28 – Web Traffic Analysis

**Date:** 29 July 2026  
**Domain:** Cybersecurity  
**Organization:** Novem Controls, Mohali

## Objective

To understand web traffic analysis, network packet
inspection, HTTP communication monitoring, and
techniques used to identify suspicious activities
and sensitive information exposure.

## Topics Covered

- Introduction to Web Traffic Analysis
- Network Packet Analysis
- Wireshark
- Tcpdump
- HTTP and HTTPS Traffic Analysis
- Packet Filtering
- Network Traffic Monitoring
- Sensitive Data Exposure
- Data Leakage Prevention
- Security Analysis and Reporting

## Concepts Learned

### 1. Introduction to Web Traffic Analysis

Web traffic analysis is the process of examining
communication between clients, servers, and other
network devices.

It helps cybersecurity professionals understand
network behavior, identify suspicious activities,
and investigate potential security incidents.

### 2. Network Packet Analysis

A network packet is a unit of data transmitted
between devices over a network.

Network packets may contain information such as:

- Source IP address.
- Destination IP address.
- Source port.
- Destination port.
- Communication protocol.
- Packet headers.
- Payload data.

Packet analysis helps identify communication
patterns and potential security weaknesses.

### 3. Wireshark

Wireshark is an open-source network protocol
analyzer used to capture and examine network
traffic.

Major features include:

- Real-time packet capturing.
- Network protocol identification.
- Packet filtering.
- HTTP traffic analysis.
- TCP and UDP traffic inspection.
- Network troubleshooting.
- Security incident investigation.
- Packet capture file analysis.

### 4. Wireshark Interface

| Component | Description |
|---|---|
| Packet List | Displays captured network packets |
| Packet Details | Displays protocol and packet information |
| Packet Bytes | Displays raw packet data |
| Display Filter | Filters displayed packets |
| Capture Interface | Selects a network interface for capturing |

### 5. Wireshark Display Filters

| Filter | Purpose |
|---|---|
| http | Displays HTTP packets |
| tls | Displays TLS-related packets |
| tcp | Displays TCP packets |
| udp | Displays UDP packets |
| dns | Displays DNS packets |
| icmp | Displays ICMP packets |
| tcp.port == 80 | Displays traffic associated with TCP port 80 |
| tcp.port == 443 | Displays traffic associated with TCP port 443 |
| ip.addr == 192.168.1.10 | Displays packets associated with the specified IP address |

Packet capturing should only be performed
on authorized networks and laboratory systems.

### 6. Tcpdump

Tcpdump is a command-line network packet
capture and analysis utility.

It allows users to examine network communication
directly through the Linux terminal.

Displaying available network interfaces:

```bash
tcpdump -D
```

Capturing packets on the local loopback interface:

```bash
sudo tcpdump -i lo
```

Capturing local HTTP traffic:

```bash
sudo tcpdump -i lo port 80
```

Saving captured packets to a file:

```bash
sudo tcpdump -i lo -w traffic.pcap
```

Reading a saved packet capture:

```bash
tcpdump -r traffic.pcap
```

### 7. HTTP and HTTPS Traffic Analysis

| HTTP Traffic | HTTPS Traffic |
|---|---|
| Communication is unencrypted | Communication is encrypted using TLS |
| Payload may be readable during packet inspection | Application payload is generally unreadable without session keys |
| Higher risk of information exposure | Provides protection for data in transit |
| Commonly uses port 80 | Commonly uses port 443 |

HTTPS reduces the risk of unauthorized
inspection and modification of transmitted
information.

### 8. Packet Filtering

Packet filtering allows security professionals
to focus on relevant network communication
instead of analyzing every captured packet.

Filtering can be performed according to:

- IP addresses.
- Port numbers.
- Network protocols.
- Source and destination devices.
- Packet characteristics.
- Communication sessions.

Effective filtering improves the efficiency
of network traffic analysis.

### 9. Suspicious Network Activities

Common indicators of potentially suspicious
network behavior include:

- Unexpected network connections.
- Unusual outbound traffic.
- Repeated connection attempts.
- Excessive DNS requests.
- Communication with unfamiliar destinations.
- Unexpectedly large data transfers.
- Unencrypted transmission of confidential data.
- Unauthorized communication from applications.

These indicators require further investigation
before confirming malicious activity.

### 10. Sensitive Information Exposure

Improperly secured network communication may
result in the exposure of confidential information.

Examples include:

- Usernames and passwords.
- API keys.
- Authentication tokens.
- Session identifiers.
- Personal information.
- Confidential application data.
- Internal network information.
- Database credentials.

Sensitive information should be protected
during transmission, processing, and storage.

### 11. Data Leakage Prevention

Data Leakage Prevention (DLP) refers to security
techniques used to identify, monitor, and prevent
unauthorized disclosure of sensitive information.

Common data leakage sources include:

- Unencrypted network communication.
- Publicly accessible software repositories.
- Confidential documents.
- Application logs.
- Insecure configuration files.
- Hardcoded credentials.
- Unauthorized file sharing.
- Exposed document metadata.

Organizations can reduce information leakage
through appropriate access controls, encryption,
monitoring, and automated security scanning.

### 12. Web Traffic Analysis Workflow

```text
Define Authorized Scope
          |
          v
Capture Network Traffic
          |
          v
Apply Packet Filters
          |
          v
Examine Network Protocols
          |
          v
Identify Suspicious Activities
          |
          v
Analyze Information Exposure
          |
          v
Classify Security Risks
          |
          v
Generate Security Report
```

### 13. Network Traffic Analysis and File Analysis

| Network Traffic Analysis | File Security Analysis |
|---|---|
| Examines network communication | Examines stored file contents |
| Analyzes packets and protocols | Analyzes source code and documents |
| Identifies suspicious connections | Identifies potentially exposed secrets |
| Focuses on data in transit | Focuses on data stored in files |
| Uses packet capture utilities | Uses pattern matching and entropy analysis |

Both approaches contribute to identifying
information exposure and improving cybersecurity.

### 14. Application in LeakLens

The concepts of information exposure and data
leakage prevention are directly relevant to
the LeakLens project.

LeakLens focuses on detecting potentially
sensitive information within uploaded files
and software project archives.

Its proposed functionality includes:

- Automated source code scanning.
- Individual file and ZIP archive analysis.
- Hardcoded password detection.
- API key identification.
- Authentication token detection.
- Entropy-based secret identification.
- File metadata analysis.
- Security severity classification.
- Interactive security findings dashboard.
- Downloadable PDF security reports.

Unlike network traffic analysis tools, LeakLens
primarily examines stored file contents rather
than live network communication.

### 15. Security Best Practices

- Use HTTPS for sensitive communication.
- Monitor authorized network traffic regularly.
- Avoid transmitting credentials in plaintext.
- Protect authentication tokens and API keys.
- Restrict access to packet capture files.
- Avoid storing sensitive information in logs.
- Regularly scan source code and project files.
- Mask confidential values in security reports.
- Revoke and rotate exposed credentials.
- Apply appropriate data protection policies.

## Practical Activities

- Study of web traffic analysis techniques.
- Understanding network packet structure.
- Exploring Wireshark features and interface.
- Studying network packet filtering.
- Understanding Tcpdump commands.
- Comparison of HTTP and HTTPS communication.
- Studying indicators of suspicious network activity.
- Understanding sensitive information exposure.
- Exploring data leakage prevention techniques.
- Comparing network traffic analysis with
  automated file security analysis.
- Studying relevant security concepts for LeakLens.

## Tools and Technologies Studied

- Wireshark
- Tcpdump
- Linux Terminal
- Browser Developer Tools
- HTTP and HTTPS
- TCP/IP Protocols
- PCAP File Format
- Python
- Data Leakage Prevention Techniques

## Learning Outcomes

- Understood the fundamentals of web traffic analysis.
- Learned the structure of network packets.
- Understood Wireshark functionality.
- Learned basic packet filtering techniques.
- Developed knowledge of Tcpdump commands.
- Understood HTTP and HTTPS traffic differences.
- Identified indicators of suspicious communication.
- Learned the risks of sensitive information exposure.
- Understood data leakage prevention concepts.
- Identified differences between network traffic
  analysis and file-based security analysis.
- Developed knowledge relevant to the LeakLens
  sensitive information detection system.

## Conclusion

The twenty-eighth day of industrial training focused
on web traffic analysis, network packet inspection,
security monitoring, and data leakage prevention.

The session helped me understand how sensitive
information may become exposed through insecure
network communication and improper data handling.

These concepts provided useful knowledge for the
LeakLens project, particularly in identifying
potential information exposure, classifying security
findings, protecting confidential data, and
generating structured security reports.
