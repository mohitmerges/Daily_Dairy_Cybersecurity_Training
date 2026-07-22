
# Day 23 – Phishing and Social Engineering

**Date:** 22 July 2026  
**Domain:** Cybersecurity  
**Organization:** Novem Controls, Mohali

## Objective

To understand phishing attacks, social engineering
techniques, human-related security vulnerabilities,
and preventive measures used to protect individuals
and organizations against information theft.

## Topics Covered

- Introduction to Phishing
- Types of Phishing Attacks
- Social Engineering
- Human Vulnerabilities
- Phishing Detection Techniques
- Credential Theft
- Sensitive Information Exposure
- Phishing Prevention
- Cybersecurity Awareness

## Concepts Learned

### 1. Introduction to Phishing

Phishing is a cyberattack in which attackers attempt
to deceive individuals into revealing confidential
information or performing unauthorized actions.

Attackers often impersonate trusted organizations,
financial institutions, or legitimate individuals.

Common information targeted by phishing includes:

- Usernames and passwords.
- Banking information.
- Credit card details.
- One-time passwords.
- Authentication tokens.
- Personal information.
- Organizational credentials.

### 2. Types of Phishing Attacks

| Type | Description |
|---|---|
| Email Phishing | Fraudulent emails designed to deceive users |
| Spear Phishing | Targeted phishing against specific individuals |
| Whaling | Phishing targeting senior organizational executives |
| Smishing | Phishing through SMS messages |
| Vishing | Phishing through voice calls |
| Clone Phishing | Fraudulent copies of legitimate messages |
| QR Phishing | Phishing through malicious QR codes |

### 3. Social Engineering

Social engineering is a manipulation technique
that exploits human behavior to obtain confidential
information or unauthorized access.

Instead of directly exploiting technical
vulnerabilities, social engineering primarily
targets human trust and decision-making.

### 4. Common Social Engineering Techniques

| Technique | Description |
|---|---|
| Pretexting | Uses a fabricated situation to obtain information |
| Baiting | Uses attractive offers to deceive individuals |
| Impersonation | Pretends to be a trusted person or organization |
| Tailgating | Gains unauthorized physical access by following an authorized person |
| Quid Pro Quo | Offers a service or benefit in exchange for information |
| Scareware | Uses fear to manipulate users into taking actions |

### 5. Psychological Factors

Social engineering attacks commonly exploit
human emotions and psychological factors.

These include:

- Fear.
- Trust.
- Curiosity.
- Urgency.
- Greed.
- Authority.
- Sympathy.
- Lack of security awareness.

Understanding these factors helps individuals
recognize suspicious communication and avoid
making unsafe decisions.

### 6. Phishing Warning Signs

Common indicators of phishing include:

- Suspicious sender addresses.
- Unexpected attachments.
- Unfamiliar website links.
- Requests for confidential information.
- Unusual domain names.
- Spelling and grammatical errors.
- Unexpected financial offers.
- Urgent requests for payments.
- Threats of account suspension.
- Requests for passwords or OTPs.

No single indicator confirms that a message
is malicious. Multiple factors should be
examined before reaching a conclusion.

### 7. Phishing Attack Overview

```text
Fraudulent Communication
            |
            v
User Receives Suspicious Message
            |
            v
Attempt to Manipulate the User
            |
            v
Potential Credential Exposure
            |
            v
Unauthorized Account Access
            |
            v
Financial or Information Loss
```

### 8. Phishing Detection Techniques

Phishing detection involves analyzing messages,
URLs, domains, and other characteristics to
identify suspicious activities.

Common detection methods include:

- Sender address verification.
- URL structure analysis.
- Domain reputation checking.
- Email header analysis.
- Attachment inspection.
- Content-based detection.
- Security awareness techniques.
- Automated threat detection systems.

### 9. Credential Theft

Credential theft refers to the unauthorized
acquisition of authentication information.

Examples include:

- Account passwords.
- API keys.
- Access tokens.
- Session identifiers.
- Database credentials.
- Private authentication keys.

Compromised credentials may result in
unauthorized account access, data theft,
financial losses, and organizational
security incidents.

### 10. Accidental Credential Exposure

Sensitive credentials may also become exposed
without a direct phishing attack.

Common causes include:

- Hardcoded passwords in source code.
- Publicly accessible configuration files.
- Exposed environment files.
- Unprotected application logs.
- Accidental publication of API keys.
- Confidential information in documents.
- Insecure GitHub repositories.

Organizations should regularly examine their
software projects and documents to identify
potential sensitive information exposure.

### 11. Relationship with LeakLens

Phishing and accidental data leakage are
different security problems, but both can
result in credential exposure and unauthorized
access.

The LeakLens project focuses on detecting
potentially sensitive information within
uploaded files and software projects.

Its proposed security capabilities include:

- Hardcoded credential detection.
- API key identification.
- Authentication token detection.
- Sensitive configuration analysis.
- File metadata inspection.
- Security severity classification.
- Automated security reporting.

These capabilities can help developers identify
accidental information exposure before publishing
or distributing their software projects.

### 12. Phishing Prevention Techniques

- Verify sender identities.
- Avoid opening suspicious attachments.
- Examine URLs before visiting websites.
- Enable multi-factor authentication.
- Never share passwords or OTPs.
- Use strong and unique passwords.
- Report suspicious emails and messages.
- Keep operating systems and browsers updated.
- Use email filtering and security tools.
- Conduct regular cybersecurity awareness training.

### 13. Organizational Security Measures

Organizations can reduce phishing and credential
exposure risks through:

- Employee security awareness programs.
- Email security gateways.
- Multi-factor authentication.
- Access control policies.
- Security monitoring systems.
- Data loss prevention mechanisms.
- Automated secret scanning.
- Regular security audits.
- Incident response procedures.
- Secure credential management.

### 14. Response to Credential Exposure

If sensitive credentials become exposed,
appropriate corrective actions include:

- Revoke compromised credentials.
- Reset affected passwords.
- Rotate exposed API keys and tokens.
- Review account activity.
- Remove sensitive information from affected files.
- Investigate the source of exposure.
- Notify responsible security personnel.
- Implement measures to prevent future exposure.

## Practical Activities

- Study of different phishing attack categories.
- Understanding social engineering techniques.
- Analysis of illustrative phishing messages.
- Identification of common phishing warning signs.
- Understanding human-related security vulnerabilities.
- Study of credential theft and information exposure.
- Exploring phishing prevention techniques.
- Understanding accidental secret exposure in
  software projects.
- Studying organizational security awareness practices.

## Tools and Technologies Studied

- Web Browser
- Browser Developer Tools
- Email Header Analysis
- URL Analysis Utilities
- Domain Verification Techniques
- Cybersecurity Awareness Resources
- Sensitive Data Detection Concepts

## Learning Outcomes

- Understood the fundamentals of phishing attacks.
- Learned different types of phishing.
- Understood social engineering techniques.
- Identified psychological factors exploited by attackers.
- Learned common phishing detection methods.
- Understood the consequences of credential theft.
- Identified causes of accidental information exposure.
- Learned phishing prevention and response techniques.
- Understood the importance of automated secret
  detection in organizational cybersecurity.

## Conclusion

The twenty-third day of industrial training focused
on phishing attacks, social engineering, credential
theft, and cybersecurity awareness.

The session helped me understand how human vulnerabilities
and insecure information handling can lead to unauthorized
access and sensitive data exposure.

These concepts are relevant to the LeakLens project,
which aims to identify exposed credentials, secret
keys, and confidential information within software
projects and uploaded files to reduce accidental
data leakage.
