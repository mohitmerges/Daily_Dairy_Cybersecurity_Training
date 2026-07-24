
# Day 25 – Automated Security Checks

**Date:** 24 July 2026  
**Domain:** Cybersecurity  
**Organization:** Novem Controls, Mohali

## Objective

To understand cybersecurity automation, Python-based
security checks, pattern matching, file analysis,
and automated identification of potential security risks.

## Topics Covered

- Introduction to Security Automation
- Manual and Automated Security Testing
- Python in Cybersecurity
- Automated File Analysis
- Regular Expression-Based Detection
- Entropy Analysis
- Secret and Credential Detection
- Automated Risk Classification
- Security Report Generation

## Concepts Learned

### 1. Introduction to Security Automation

Security automation involves using software,
scripts, and predefined rules to perform
cybersecurity tasks with reduced manual effort.

It helps organizations identify security risks,
monitor system activities, and improve the
efficiency of security assessments.

### 2. Manual and Automated Security Testing

| Manual Testing | Automated Testing |
|---|---|
| Requires human involvement | Uses scripts and software tools |
| Generally time-consuming | Faster for repetitive tasks |
| Suitable for contextual analysis | Suitable for large-scale analysis |
| Depends on individual expertise | Depends on detection rules |
| Difficult to scale | Easier to scale |
| Provides detailed human judgment | Provides consistent results |

Combining manual verification with automated
testing improves security assessment reliability.

### 3. Python in Cybersecurity

Python is widely used in cybersecurity because
of its simple syntax, extensive libraries,
and automation capabilities.

Applications of Python include:

- Network monitoring.
- Log file analysis.
- File integrity verification.
- Security automation.
- Vulnerability assessment.
- Sensitive information detection.
- Metadata extraction.
- Security report generation.

### 4. Python Modules for Security Automation

| Module | Purpose |
|---|---|
| os | Operating system and file operations |
| re | Regular expression-based pattern matching |
| hashlib | Hash generation and integrity verification |
| math | Mathematical calculations and entropy analysis |
| zipfile | ZIP archive processing |
| pathlib | File and directory path management |
| json | Structured data processing |
| datetime | Date and time management |

### 5. Automated File Analysis

Automated file analysis involves examining
file contents and properties using software
to identify potentially sensitive information.

Common file types include:

- Text files.
- Python source files.
- HTML and JavaScript files.
- JSON and XML files.
- Configuration files.
- Environment files.
- PDF documents.
- ZIP archives.

Different file formats may require different
extraction and analysis techniques.

### 6. Regular Expression-Based Security Checks

Regular expressions can be used to identify
predefined sensitive information patterns.

Example using synthetic test data:

```python
import re

content = """
email = "demo@example.com"
password = "DEMO_PASSWORD"
"""

patterns = {
    "Email Address": r"[\w.-]+@[\w.-]+\.\w+",
    "Password": r'password\s*=\s*"[^"]+"'
}

for name, pattern in patterns.items():
    if re.search(pattern, content):
        print(name, "- Potential finding detected")
```

Illustrative output:

```text
Email Address - Potential finding detected
Password - Potential finding detected
```

Detected sensitive values should be masked
before being displayed or stored in reports.

### 7. Entropy Analysis

Entropy measures the randomness or unpredictability
of information.

Randomly generated passwords, API keys,
and authentication tokens may have relatively
high entropy.

Shannon entropy is calculated using:

H = -sum(p(x) * log2(p(x)))

Where:

- H represents entropy.
- p(x) represents the probability of a character.
- log2 represents the base-2 logarithm.

Example:

```python
import math

def calculate_entropy(text):
    if not text:
        return 0

    entropy = 0

    for character in set(text):
        probability = text.count(character) / len(text)
        entropy -= probability * math.log2(probability)

    return entropy

print(calculate_entropy("aaaaaa"))
print(calculate_entropy("aB9xK2"))
```

Illustrative output:

```text
0.0
2.584962500721156
```

High entropy can indicate potentially random
information, but it does not independently
confirm that a value is a secret.

Combining entropy analysis with pattern matching
and contextual checks improves detection accuracy.

### 8. Secret and Credential Detection

Secret detection involves identifying potentially
confidential authentication information within
software projects and documents.

Common detection categories include:

- Hardcoded passwords.
- API keys.
- Access tokens.
- Database connection strings.
- Private keys.
- Cloud service credentials.
- Environment variables.
- Sensitive configuration information.

Automated detection can help developers identify
accidental credential exposure before publishing
their software projects.

### 9. File Metadata Analysis

Metadata provides additional information about
a file and its properties.

Common metadata attributes include:

- File name.
- File size.
- File type.
- Creation or modification timestamps.
- Author information, when available.
- Document properties.
- Application information.

Metadata may unintentionally reveal confidential
information about individuals, organizations,
or internal software environments.

### 10. Automated Risk Classification

Detected security findings can be categorized
according to their potential impact.

| Finding | Illustrative Severity |
|---|---|
| Exposed private key | Critical |
| Hardcoded API key | High |
| Hardcoded password | High |
| Sensitive configuration information | Medium |
| Potentially sensitive email address | Low |
| Unnecessary document metadata | Low |

Actual severity depends on the sensitivity,
validity, permissions, and exposure of the
detected information.

### 11. Automated Security Checking Workflow

```text
Upload or Select Files
          |
          v
Validate Input Files
          |
          v
Extract File Contents
          |
          v
Apply Pattern Matching
          |
          v
Perform Entropy Analysis
          |
          v
Examine File Metadata
          |
          v
Classify Security Findings
          |
          v
Display Results
          |
          v
Generate Security Report
```

### 12. Advantages of Security Automation

- Reduces repetitive manual operations.
- Improves security assessment efficiency.
- Supports analysis of multiple files.
- Provides consistent security checks.
- Helps identify accidental data exposure.
- Improves security documentation.
- Supports faster security risk identification.
- Enables automated report generation.

### 13. Limitations of Security Automation

- May generate false positive findings.
- May fail to detect unknown secret formats.
- Depends on predefined detection rules.
- Requires regular improvements.
- May have limited contextual understanding.
- Cannot guarantee complete data protection.
- Requires manual verification of important findings.

### 14. Application in LeakLens

The concepts studied during this session are
directly relevant to the development of LeakLens,
an automated sensitive information and secret
detection system.

The proposed project functionality includes:

- Uploading individual files and ZIP archives.
- Automated file content analysis.
- Regular expression-based secret detection.
- Entropy-based detection of suspicious values.
- File metadata examination.
- Security severity classification.
- Interactive security findings dashboard.
- Downloadable PDF security reports.

The project aims to reduce accidental information
exposure by identifying potentially sensitive
information before files are publicly shared.

### 15. Security Best Practices

- Never store confidential credentials directly
  inside application source code.
- Use secure credential management mechanisms.
- Exclude sensitive configuration files from
  public repositories.
- Validate uploaded files and archive paths.
- Restrict access to scanned information.
- Mask detected secrets in security reports.
- Verify automated security findings.
- Revoke and rotate exposed credentials.
- Regularly perform authorized security scans.

## Practical Activities

- Study of cybersecurity automation techniques.
- Understanding Python-based security utilities.
- Exploring regular expression-based detection.
- Studying automated file analysis.
- Understanding entropy calculation.
- Examining sensitive information patterns.
- Studying file metadata analysis.
- Understanding automated risk classification.
- Exploring security report generation.
- Studying the proposed detection workflow
  for the LeakLens project.

## Tools and Technologies Studied

- Python
- Visual Studio Code
- Regular Expressions
- Python OS Module
- Python Math Module
- Hashlib
- ZIP File Processing
- File Metadata Analysis
- Markdown Documentation

## Learning Outcomes

- Understood the fundamentals of security automation.
- Learned the differences between manual and
  automated security testing.
- Understood Python applications in cybersecurity.
- Learned regular expression-based detection.
- Understood entropy analysis and its limitations.
- Developed knowledge of automated file analysis.
- Learned sensitive information detection techniques.
- Understood automated security risk classification.
- Developed knowledge of security report generation.
- Understood the proposed architecture and detection
  workflow of the LeakLens project.

## Conclusion

The twenty-fifth day of industrial training focused
on automated security checks, Python programming,
pattern matching, entropy analysis, and sensitive
information detection.

The session helped me understand how cybersecurity
tasks can be automated to reduce manual effort and
improve security assessment efficiency.

These concepts established an important technical
foundation for LeakLens, particularly its automated
file scanning engine, secret detection mechanisms,
metadata analysis, security dashboard, and PDF
report generation.
