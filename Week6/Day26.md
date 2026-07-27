
# Day 26 – Web Security Tools

**Date:** 27 July 2026  
**Domain:** Cybersecurity  
**Organization:** Novem Controls, Mohali

## Objective

To understand various web application security tools,
their features, and their applications in identifying
security vulnerabilities, analyzing web communication,
and detecting sensitive information exposure.

## Topics Covered

- Introduction to Web Security Tools
- Burp Suite
- OWASP ZAP
- Nikto
- Browser Developer Tools
- HTTP Traffic Analysis
- Automated Vulnerability Scanning
- Secret Scanning Tools
- Security Findings and Reporting

## Concepts Learned

### 1. Introduction to Web Security Tools

Web security tools are software applications used
to examine websites, web applications, and server
configurations for potential security weaknesses.

These tools help cybersecurity professionals
identify vulnerabilities, analyze communication,
and improve application security.

### 2. Burp Suite

Burp Suite is a web application security testing
platform used for authorized security assessments
and HTTP request analysis.

Major components of Burp Suite include:

| Component | Purpose |
|---|---|
| Proxy | Intercepts HTTP and HTTPS communication |
| Repeater | Resends and examines individual HTTP requests |
| Intruder | Automates customized request testing |
| Decoder | Encodes and decodes data |
| Comparer | Compares different data values |
| Target | Organizes information about tested applications |
| Scanner | Performs automated vulnerability checks in supported editions |

### 3. Burp Suite Working Architecture

```text
      Web Browser
           |
           v
    Burp Suite Proxy
           |
           v
       Web Server
           |
           v
      HTTP Response
           |
           v
    Security Analysis
```

Burp Suite allows security professionals to examine
requests, responses, headers, cookies, and other
communication parameters within an authorized scope.

### 4. OWASP ZAP

OWASP ZAP, also known as Zed Attack Proxy, is an
open-source web application security testing tool.

Major features include:

- HTTP request and response analysis.
- Intercepting proxy.
- Passive security scanning.
- Active security scanning.
- Website crawling.
- Vulnerability identification.
- Security alert generation.
- Automated report preparation.

Active scanning should only be performed against
applications for which proper authorization exists.

### 5. Nikto

Nikto is an open-source web server security scanner
used to identify potentially insecure configurations
and known web server security issues.

Its capabilities include:

- Web server configuration analysis.
- Identification of outdated software.
- Detection of potentially insecure files.
- Examination of HTTP headers.
- Identification of unnecessary information exposure.
- Security scan reporting.

Example using an authorized local web server:

```bash
nikto -h http://localhost
```

The generated findings require further verification
before being classified as confirmed vulnerabilities.

### 6. Comparison of Web Security Tools

| Tool | Primary Application |
|---|---|
| Burp Suite | Web application security testing |
| OWASP ZAP | Automated and manual web security analysis |
| Nikto | Web server security assessment |
| Nmap | Network discovery and service identification |
| Wireshark | Network traffic analysis |
| Curl | HTTP request and response inspection |
| Browser Developer Tools | Client-side application analysis |

### 7. Browser Developer Tools

Browser developer tools provide built-in functionality
for examining web application behavior.

Important capabilities include:

- Inspecting HTML and CSS.
- Examining JavaScript source files.
- Monitoring network requests.
- Analyzing HTTP headers.
- Viewing browser cookies.
- Examining local and session storage.
- Identifying application errors.

Confidential information should not be unnecessarily
stored in client-side source code or browser storage.

### 8. Passive and Active Security Scanning

| Passive Scanning | Active Scanning |
|---|---|
| Observes existing communication | Sends additional requests for testing |
| Does not intentionally modify requests | May use modified testing requests |
| Generally lower operational impact | May affect application performance |
| Identifies visible security weaknesses | Performs additional vulnerability checks |

Both techniques are useful for authorized web
application security assessments.

### 9. Secret Scanning Tools

Secret scanning tools examine source code,
configuration files, and software repositories
to identify potentially exposed credentials.

Examples include:

| Tool | Purpose |
|---|---|
| Gitleaks | Detects potentially exposed secrets in repositories |
| TruffleHog | Identifies credentials and sensitive tokens |
| detect-secrets | Detects potential secrets using configurable plugins |
| GitHub Secret Scanning | Identifies supported secret patterns in repositories |

Common detection techniques include:

- Regular expression-based pattern matching.
- Entropy analysis.
- Keyword-based detection.
- Context-based analysis.
- Repository history scanning.

### 10. Sensitive Information Exposure

Web applications and software projects may
accidentally expose sensitive information through:

- JavaScript source files.
- Configuration files.
- Environment files.
- Application logs.
- Public Git repositories.
- API responses.
- Uploaded documents.
- Document metadata.

Common exposed information includes:

- Passwords.
- API keys.
- Access tokens.
- Database connection strings.
- Private keys.
- Internal configuration details.

Automated secret scanning helps identify these
potential exposures before software deployment
or public distribution.

### 11. Web Security Assessment Workflow

```text
Define Authorized Scope
          |
          v
Examine Web Application
          |
          v
Analyze HTTP Communication
          |
          v
Perform Security Checks
          |
          v
Identify Potential Vulnerabilities
          |
          v
Verify Security Findings
          |
          v
Classify Risk Severity
          |
          v
Generate Security Report
```

### 12. Application of Security Tools in LeakLens

Studying existing security tools provides useful
knowledge for designing the LeakLens project.

LeakLens focuses on automated detection of
potentially sensitive information within uploaded
files and software project archives.

The proposed functionality includes:

- Individual file scanning.
- ZIP archive scanning.
- Source code analysis.
- Hardcoded password detection.
- API key and token identification.
- Regular expression-based detection.
- Entropy-based analysis.
- Document metadata extraction.
- Security severity classification.
- Interactive security findings dashboard.
- Downloadable PDF security reports.

Unlike general network and web vulnerability
scanners, LeakLens primarily focuses on accidental
information exposure within file contents and
software projects.

### 13. Proposed LeakLens Security Workflow

```text
Upload File or ZIP Archive
          |
          v
Validate Uploaded Input
          |
          v
Extract File Contents
          |
          v
Apply Secret Detection Rules
          |
          v
Perform Entropy Analysis
          |
          v
Analyze File Metadata
          |
          v
Classify Security Findings
          |
          v
Display Dashboard Results
          |
          v
Generate PDF Security Report
```

### 14. Limitations of Automated Security Tools

- May generate false positive findings.
- May fail to detect unknown vulnerabilities.
- Depend on available detection rules.
- Require regular updates and maintenance.
- May have limited contextual understanding.
- Cannot guarantee complete application security.
- Require manual verification of important findings.

### 15. Security Best Practices

- Perform security testing only on authorized systems.
- Protect confidential information collected during testing.
- Avoid storing actual credentials in test files.
- Mask sensitive values in security reports.
- Review automated findings before taking action.
- Regularly update security tools.
- Protect uploaded files against unauthorized access.
- Revoke and rotate exposed credentials.
- Follow responsible vulnerability reporting practices.

## Practical Activities

- Study of commonly used web security tools.
- Understanding Burp Suite architecture.
- Exploring HTTP interception concepts.
- Study of OWASP ZAP security scanning features.
- Understanding Nikto web server analysis.
- Examining browser developer tools.
- Studying passive and active scanning techniques.
- Comparing existing secret scanning tools.
- Understanding automated security reporting.
- Exploring suitable detection techniques for LeakLens.

## Tools and Technologies Studied

- Burp Suite
- OWASP ZAP
- Nikto
- Nmap
- Wireshark
- Curl
- Browser Developer Tools
- Gitleaks
- TruffleHog
- Python
- Regular Expressions
- Visual Studio Code

## Learning Outcomes

- Understood commonly used web security tools.
- Learned the fundamentals of HTTP interception.
- Understood Burp Suite and OWASP ZAP functionality.
- Developed knowledge of web server security scanning.
- Learned the differences between passive and active scanning.
- Understood existing secret scanning approaches.
- Identified techniques for sensitive information detection.
- Learned the limitations of automated security tools.
- Developed knowledge of security findings and reporting.
- Identified suitable techniques for the proposed
  LeakLens security scanning system.

## Conclusion

The twenty-sixth day of industrial training focused
on web application security tools, automated
vulnerability scanning, HTTP analysis, and existing
secret detection solutions.

The session helped me understand how cybersecurity
tools automate security assessments and identify
potential weaknesses in applications and software
projects.

Studying these tools provided useful technical
knowledge for designing LeakLens, particularly
its file scanning engine, secret detection rules,
entropy analysis, metadata inspection, security
dashboard, and automated PDF reporting system.
