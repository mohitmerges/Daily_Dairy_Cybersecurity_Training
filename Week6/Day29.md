
# Day 29 – Security Risk Assessment

**Date:** 30 July 2026  
**Domain:** Cybersecurity  
**Organization:** Novem Controls, Mohali

## Objective

To understand cybersecurity risk assessment,
security threat identification, vulnerability
classification, risk evaluation, and mitigation
techniques for protecting sensitive information.

## Topics Covered

- Introduction to Security Risk Assessment
- Threat and Vulnerability Identification
- Risk Identification
- Risk Analysis and Evaluation
- Risk Assessment Matrix
- Security Severity Classification
- Risk Mitigation Techniques
- Sensitive Data Exposure Assessment
- Security Recommendations
- Project Requirement Analysis

## Concepts Learned

### 1. Introduction to Security Risk Assessment

Security risk assessment is a systematic process
of identifying, analyzing, and evaluating potential
threats and vulnerabilities that may affect
computer systems, applications, networks,
and sensitive information.

Its primary objective is to help organizations
understand security risks and implement suitable
protective measures.

### 2. Components of Security Risk

| Component | Description |
|---|---|
| Asset | Valuable information, system, or resource |
| Threat | Potential cause of security damage |
| Vulnerability | Weakness that may be exploited |
| Likelihood | Probability of a security incident |
| Impact | Potential consequences of an incident |
| Risk | Combination of likelihood and impact |

### 3. Risk Identification

Risk identification involves recognizing potential
security threats and weaknesses within an
organization or application.

Common cybersecurity risks include:

- Unauthorized system access.
- Sensitive information exposure.
- Hardcoded credentials.
- Insecure software configurations.
- Outdated applications.
- Malware infections.
- Weak authentication mechanisms.
- Accidental data leakage.
- Improper file handling.

### 4. Risk Analysis

Risk analysis involves determining the likelihood
and potential impact of an identified security risk.

A simplified risk calculation model is:

Risk Score = Likelihood × Impact

Both likelihood and impact may be assigned
numerical values based on predefined criteria.

### 5. Risk Assessment Matrix

| Likelihood / Impact | Low (1) | Medium (2) | High (3) |
|---|---|---|---|
| Low (1) | 1 | 2 | 3 |
| Medium (2) | 2 | 4 | 6 |
| High (3) | 3 | 6 | 9 |

Illustrative risk classification:

| Risk Score | Severity |
|---|---|
| 1–2 | Low |
| 3–4 | Medium |
| 6 | High |
| 9 | Critical |

The classification thresholds may vary depending
on organizational security requirements.

### 6. Security Severity Classification

Security findings are classified according to
their potential consequences and urgency.

#### Critical

Security weaknesses that may cause severe damage
or significant unauthorized access.

#### High

Important security risks requiring urgent
investigation and remediation.

#### Medium

Security weaknesses that may lead to information
exposure or system compromise under certain conditions.

#### Low

Minor security weaknesses or observations with
limited potential impact.

### 7. Risk Assessment Process

```text
Identify Valuable Assets
          |
          v
Identify Potential Threats
          |
          v
Identify Vulnerabilities
          |
          v
Evaluate Likelihood
          |
          v
Evaluate Potential Impact
          |
          v
Calculate Risk Severity
          |
          v
Recommend Security Measures
          |
          v
Generate Assessment Report
```

### 8. Sensitive Data Exposure Assessment

Sensitive information exposure is an important
cybersecurity risk for software development
organizations and individual developers.

Common sensitive information includes:

- API keys.
- Hardcoded passwords.
- Authentication tokens.
- Database credentials.
- Private cryptographic keys.
- Environment variables.
- Personal information.
- Confidential document metadata.

Exposed credentials may allow unauthorized
individuals to access applications, cloud
services, databases, and organizational resources.

### 9. Sample Security Risk Assessment

| Security Finding | Illustrative Severity | Recommended Action |
|---|---|---|
| Exposed private key | Critical | Revoke and replace the key |
| Hardcoded API key | High | Rotate the key and use secure storage |
| Hardcoded password | High | Remove and reset the password |
| Database connection string | High | Restrict access and rotate credentials |
| Sensitive configuration file | Medium | Apply appropriate access controls |
| Suspicious high-entropy string | Medium | Perform manual verification |
| Exposed email address | Low | Review information sensitivity |
| Unnecessary document metadata | Low | Remove unnecessary metadata |

The actual severity depends on the validity,
permissions, context, and exposure of the
detected information.

### 10. Risk Mitigation Strategies

| Strategy | Description |
|---|---|
| Risk Avoidance | Eliminating activities that introduce unacceptable risks |
| Risk Reduction | Implementing controls to reduce likelihood or impact |
| Risk Transfer | Transferring certain financial consequences to another party |
| Risk Acceptance | Accepting a risk within defined organizational limits |

### 11. False Positives and False Negatives

Automated security assessment systems may
produce inaccurate detection results.

- False Positive: A security finding is reported
  even though the detected information does not
  represent an actual security risk.

- False Negative: An existing security risk
  remains undetected by the scanning system.

Combining multiple detection techniques and
manual verification can improve assessment
reliability.

### 12. Risk Assessment in LeakLens

The LeakLens project aims to identify potentially
sensitive information within uploaded files
and software projects.

The proposed security assessment mechanism
includes:

- Scanning uploaded file contents.
- Identifying predefined secret patterns.
- Detecting suspicious high-entropy strings.
- Examining document metadata.
- Identifying affected files.
- Classifying detected security findings.
- Providing remediation recommendations.
- Generating structured PDF security reports.

Risk classification helps users prioritize
important security findings instead of
manually examining every detected observation.

### 13. Proposed LeakLens Risk Classification

| Severity | Detection Category |
|---|---|
| Critical | Potentially exposed private cryptographic keys |
| High | API keys, passwords and authentication tokens |
| Medium | Suspicious strings and sensitive configurations |
| Low | Potentially sensitive metadata and minor information exposure |

These severity levels represent an initial
rule-based classification approach and do not
independently confirm credential validity.

### 14. Project Requirement Analysis

Based on the cybersecurity concepts studied
during the industrial training, the proposed
LeakLens project requirements include:

#### Functional Requirements

- Individual file upload functionality.
- ZIP archive upload and processing.
- Automated file content extraction.
- Regular expression-based secret detection.
- Entropy-based sensitive information analysis.
- Document metadata extraction.
- Security findings classification.
- Interactive security dashboard.
- Downloadable PDF security reports.

#### Non-Functional Requirements

- User-friendly interface.
- Efficient file processing.
- Secure handling of uploaded files.
- Appropriate file size restrictions.
- Reliable error handling.
- Maintainable application architecture.
- Protection of sensitive scan results.
- Consistent report formatting.

### 15. Security Recommendations

- Avoid storing credentials directly in source code.
- Use secure secret management mechanisms.
- Regularly scan software project files.
- Protect confidential configuration files.
- Validate uploaded files and archive paths.
- Mask sensitive information in security findings.
- Revoke and rotate exposed credentials.
- Restrict unauthorized access to security reports.
- Verify automated detection results.
- Conduct regular security risk assessments.

## Practical Activities

- Study of cybersecurity risk assessment methodology.
- Understanding threat and vulnerability identification.
- Studying likelihood and impact-based risk evaluation.
- Preparation of an illustrative risk assessment matrix.
- Understanding security severity classification.
- Analysis of sample sensitive information exposures.
- Studying risk mitigation strategies.
- Understanding false positives and false negatives.
- Identifying functional and non-functional
  requirements for LeakLens.
- Exploring suitable risk classification methods
  for automated secret detection.

## Tools and Technologies Studied

- Python
- Regular Expressions
- Risk Assessment Matrix
- Visual Studio Code
- Markdown Documentation
- Entropy Analysis
- File Metadata Analysis
- Security Reporting Techniques

## Learning Outcomes

- Understood cybersecurity risk assessment fundamentals.
- Learned threat and vulnerability identification.
- Understood likelihood and impact-based risk evaluation.
- Learned security severity classification.
- Developed knowledge of risk assessment matrices.
- Understood sensitive information exposure risks.
- Learned different risk mitigation strategies.
- Identified limitations of automated security detection.
- Understood functional and non-functional requirements.
- Developed a conceptual foundation for the
  LeakLens project architecture.

## Conclusion

The twenty-ninth day of industrial training focused
on cybersecurity risk assessment, vulnerability
classification, sensitive information exposure,
and risk mitigation techniques.

The session helped me understand how potential
security findings can be evaluated, prioritized,
and documented according to their severity.

The knowledge gained throughout the training
provided a strong foundation for the proposed
LeakLens project, which combines automated file
scanning, secret detection, entropy analysis,
metadata inspection, risk classification, and
structured security report generation.
