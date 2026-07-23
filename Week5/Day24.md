
# Day 24 – Suspicious URL Detection

**Date:** 23 July 2026  
**Domain:** Cybersecurity  
**Organization:** Novem Controls, Mohali

## Objective

To understand suspicious URL detection techniques,
URL characteristics, malicious website indicators,
and automated methods for identifying potential
web security threats.

## Topics Covered

- Introduction to Suspicious URLs
- Malicious URL Characteristics
- URL Feature Extraction
- Domain Name Analysis
- URL Shortening Services
- Regular Expression-Based Detection
- Rule-Based Security Detection
- Risk Classification
- Automated Detection Techniques

## Concepts Learned

### 1. Introduction to Suspicious URLs

A suspicious URL is a web address containing
characteristics that may indicate phishing,
malware distribution, fraudulent activity,
or other cybersecurity threats.

URL analysis helps identify potentially unsafe
web resources before users interact with them.

### 2. Characteristics of Suspicious URLs

Common indicators include:

- Unusually long URLs.
- Misspelled domain names.
- Excessive subdomains.
- Suspicious special characters.
- Unexpected use of IP addresses.
- Misleading domain names.
- Unfamiliar domain extensions.
- Unexpected redirections.
- Lack of secure communication.
- Requests for confidential information.

These indicators do not independently confirm
that a website is malicious.

### 3. URL Feature Extraction

Feature extraction is the process of identifying
important characteristics from a URL for further
security analysis.

| Feature | Description |
|---|---|
| URL Length | Total number of characters |
| Domain Length | Number of characters in the domain |
| Subdomain Count | Number of subdomain components |
| HTTPS Usage | Whether the URL uses HTTPS |
| Special Characters | Presence of unusual symbols |
| IP Address | Whether an IP address is used as the host |
| Query Parameters | Additional information included in the URL |
| Domain Reputation | Available information about domain trustworthiness |

### 4. Domain Name Analysis

Domain name analysis involves examining domain
characteristics to identify possible impersonation
and fraudulent websites.

Important considerations include:

- Domain spelling.
- Domain registration information.
- Subdomain structure.
- Domain reputation.
- Similarity to trusted domain names.
- Unexpected changes in website addresses.

Users should verify the actual domain before
providing sensitive information.

### 5. URL Shortening Services

URL shortening services convert long website
addresses into shorter links.

Although these services have legitimate uses,
shortened URLs may hide the final destination
from users.

The destination should be verified using trusted
security tools before accessing unfamiliar links.

### 6. Regular Expression-Based Detection

Regular expressions are patterns used to identify
specific characteristics within text.

They can be used for:

- URL identification.
- Email address detection.
- IP address pattern matching.
- Credential pattern detection.
- API key identification.
- Sensitive information extraction.

Example using Python:

```python
import re

text = "Visit https://example.com for information."

pattern = r"https?://[^\s]+"

urls = re.findall(pattern, text)

print(urls)
```

Illustrative output:

```text
['https://example.com']
```

Regular expressions help automate the identification
of specific patterns within large amounts of data.

### 7. Rule-Based Detection

Rule-based detection uses predefined conditions
to identify potentially suspicious characteristics.

Example security rules:

| Condition | Observation |
|---|---|
| Unusually long URL | Requires further analysis |
| Suspicious domain spelling | Possible impersonation |
| Excessive subdomains | Potentially misleading structure |
| Unencrypted communication | Confidentiality risk |
| Unknown domain reputation | Additional verification required |

Combining multiple detection rules can improve
the usefulness of automated security analysis.

### 8. Risk Classification

Detected security observations can be classified
according to their potential severity.

| Risk Level | Description |
|---|---|
| Critical | Confirmed or extremely serious security risk |
| High | Significant potential security threat |
| Medium | Suspicious characteristics requiring investigation |
| Low | Minor security observation |
| Informational | General information for further analysis |

Risk classification should consider multiple
indicators and the context of each finding.

### 9. Automated Detection Workflow

```text
Collect Input
      |
      v
Validate Input
      |
      v
Extract Relevant Features
      |
      v
Apply Detection Rules
      |
      v
Analyze Security Indicators
      |
      v
Classify Security Risks
      |
      v
Display Security Findings
      |
      v
Generate Security Report
```

### 10. Limitations of Automated Detection

Automated security detection systems may produce
incorrect or incomplete results.

Common limitations include:

- False positive findings.
- False negative findings.
- Incomplete detection rules.
- Changing cybersecurity threats.
- Limited contextual understanding.
- Dependence on available information.
- Requirement for manual verification.

Detection results should be treated as security
indicators rather than absolute conclusions.

### 11. Application of Detection Techniques in LeakLens

The concepts of feature extraction, pattern
matching, rule-based detection, and risk
classification are relevant to the LeakLens project.

Instead of focusing primarily on suspicious URLs,
LeakLens focuses on identifying potentially
sensitive information within files and software
project directories.

The proposed detection categories include:

- Hardcoded passwords.
- API keys.
- Authentication tokens.
- Database connection strings.
- Private keys.
- Environment variables.
- Sensitive configuration information.
- Confidential file metadata.

### 12. Pattern Matching in LeakLens

Regular expressions can help identify potentially
sensitive information within source code,
configuration files, and documents.

Example using synthetic test data:

```python
import re

text = 'password = "DEMO_PASSWORD"'

pattern = r'password\s*=\s*["\']([^"\']+)["\']'

matches = re.findall(pattern, text)

if matches:
    print("Potential hardcoded password detected.")
else:
    print("No matching password pattern detected.")
```

Illustrative output:

```text
Potential hardcoded password detected.
```

The detected value should be masked when
displaying security findings to prevent
additional information exposure.

### 13. Security Best Practices

- Verify suspicious website addresses.
- Avoid accessing unknown shortened URLs.
- Use trusted website reputation services.
- Avoid transmitting credentials through URLs.
- Regularly review application source code.
- Remove hardcoded passwords and API keys.
- Protect sensitive configuration files.
- Use automated security detection tools.
- Verify detected security findings.
- Revoke and rotate exposed credentials.

## Practical Activities

- Study of suspicious URL characteristics.
- Understanding URL feature extraction.
- Analysis of domain name structures.
- Studying regular expression-based detection.
- Understanding rule-based security analysis.
- Exploring automated risk classification.
- Studying false positives and false negatives.
- Understanding pattern matching for sensitive
  information detection.
- Exploring the application of detection rules
  in the LeakLens project.

## Tools and Technologies Studied

- Python
- Regular Expressions
- Web Browser
- Browser Developer Tools
- URL Analysis Utilities
- Visual Studio Code
- Rule-Based Detection Techniques

## Learning Outcomes

- Understood suspicious URL detection techniques.
- Learned common malicious URL indicators.
- Developed knowledge of feature extraction.
- Understood domain name analysis.
- Learned regular expression-based pattern matching.
- Understood rule-based security detection.
- Learned security risk classification techniques.
- Identified limitations of automated detection.
- Understood the application of pattern matching
  in sensitive data and secret detection systems.

## Conclusion

The twenty-fourth day of industrial training focused
on suspicious URL detection, feature extraction,
pattern matching, and automated security analysis.

The session helped me understand how predefined
rules and extracted characteristics can be used
to identify potential cybersecurity threats.

These concepts provided an important foundation
for the LeakLens project, particularly in developing
regular expression-based secret detection,
automated file analysis, security risk classification,
and structured security findings.
