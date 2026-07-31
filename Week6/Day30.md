
# Day 30 – LeakLens Project Planning and Architecture

**Date:** 31 July 2026  
**Domain:** Cybersecurity  
**Organization:** Novem Controls, Mohali  
**Project Name:** LeakLens

## Objective

To design the architecture, identify requirements,
select appropriate technologies, and establish the
development methodology for LeakLens, an automated
sensitive data and secret detection system.

## Project Introduction

LeakLens is a web-based cybersecurity application
designed to identify potentially exposed credentials,
secret keys, sensitive information, and confidential
metadata within uploaded files and software projects.

The system aims to reduce accidental information
leakage by providing automated security scanning,
risk classification, and structured security reports.

## Problem Statement

Developers and organizations frequently store sensitive
information inside source code, configuration files,
documents, and software project directories.

Accidental publication or sharing of these files may
expose confidential information such as:

- Hardcoded passwords.
- API keys.
- Authentication tokens.
- Database credentials.
- Private cryptographic keys.
- Environment variables.
- Confidential document metadata.

Manually examining large software projects is
time-consuming and may result in undetected
security risks.

LeakLens aims to address this problem through
automated file analysis and sensitive information
detection.

## Project Objectives

- Develop an automated sensitive data detection system.
- Identify potentially exposed credentials.
- Support individual file and ZIP archive scanning.
- Implement regular expression-based secret detection.
- Identify suspicious values using entropy analysis.
- Extract and analyze file metadata.
- Classify security findings according to severity.
- Develop a user-friendly security dashboard.
- Generate downloadable PDF security reports.
- Provide recommendations for detected security risks.

## Requirement Analysis

### 1. Functional Requirements

| Requirement | Description |
|---|---|
| File Upload | Allows users to upload individual files |
| ZIP Upload | Supports scanning of software project archives |
| Secret Detection | Identifies predefined sensitive information patterns |
| Entropy Analysis | Detects potentially random secret values |
| Metadata Analysis | Examines file and document properties |
| Risk Classification | Assigns severity levels to detected findings |
| Security Dashboard | Displays scan summaries and detailed findings |
| PDF Reporting | Generates downloadable security assessment reports |

### 2. Non-Functional Requirements

- User-friendly interface.
- Efficient file processing.
- Secure handling of uploaded files.
- Reliable error handling.
- Maintainable source code.
- Appropriate file size restrictions.
- Consistent security report formatting.
- Protection of confidential scan results.
- Responsive application design.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Backend development and security scanning |
| Flask | Web application framework |
| HTML | Frontend structure |
| CSS | Interface styling |
| JavaScript | Interactive frontend functionality |
| Regular Expressions | Sensitive information pattern detection |
| Shannon Entropy | Suspicious secret value identification |
| Zipfile | ZIP archive processing |
| ReportLab | PDF security report generation |
| Git | Source code version control |
| GitHub | Project repository and documentation |
| Visual Studio Code | Development environment |

## Proposed System Architecture

```text
             User
               |
               v
      Web-Based Interface
               |
               v
       File Upload Module
               |
               v
      File Validation Module
               |
               v
      File Content Extraction
               |
       +-------+-------+
       |       |       |
       v       v       v
    Pattern Entropy  Metadata
   Detection Analysis Analysis
       |       |       |
       +-------+-------+
               |
               v
      Security Scan Engine
               |
               v
       Risk Classification
               |
               v
       Security Dashboard
               |
               v
       PDF Report Generator
```

## Project Modules

### 1. File Upload Module

The file upload module allows users to submit
individual files and ZIP archives through the
web interface.

Proposed responsibilities include:

- Receiving uploaded files.
- Validating supported file formats.
- Checking file size restrictions.
- Managing temporary file storage.
- Preventing unsafe file handling.
- Forwarding validated files for scanning.

### 2. File Processing Module

The file processing module extracts readable
information from uploaded files.

Its responsibilities include:

- Reading text-based files.
- Processing source code files.
- Extracting supported document contents.
- Handling configuration files.
- Processing ZIP archives.
- Identifying unsupported file formats.
- Managing file processing errors.

### 3. Secret Detection Module

The secret detection module uses predefined
regular expression patterns to identify
potentially sensitive information.

Proposed detection categories include:

- Hardcoded passwords.
- API keys.
- Access tokens.
- Database connection strings.
- Private keys.
- Email addresses.
- Sensitive configuration values.

### 4. Entropy Analysis Module

The entropy analysis module examines the randomness
of strings to identify potentially sensitive values.

Shannon entropy is calculated using:

H = -sum(p(x) * log2(p(x)))

High-entropy strings are considered potential
security findings and require contextual verification.

### 5. Metadata Analysis Module

The metadata analysis module examines additional
information associated with uploaded files.

Proposed metadata attributes include:

- File name.
- File type.
- File size.
- Document author, when available.
- Document creation information.
- Modification information.
- Application-related metadata.

### 6. Risk Classification Module

The risk classification module categorizes detected
security findings according to predefined severity
rules.

| Severity | Example Finding |
|---|---|
| Critical | Potentially exposed private keys |
| High | API keys, passwords and authentication tokens |
| Medium | Suspicious high-entropy values and configurations |
| Low | Potentially sensitive metadata |

The severity classification is intended to assist
users in prioritizing findings rather than confirm
that every detected value is a valid credential.

### 7. Security Dashboard

The dashboard is intended to provide a centralized
interface for displaying security scan results.

Proposed dashboard components include:

- Total scanned files.
- Total detected security findings.
- Critical risk count.
- High risk count.
- Medium risk count.
- Low risk count.
- Detailed security findings table.
- File metadata observations.
- Recommended security actions.

### 8. PDF Report Generation Module

The report generation module is designed to convert
security scan results into a structured PDF document.

The proposed report includes:

- Project and scan information.
- Scan summary.
- Detected security findings.
- Affected file names.
- Risk severity classification.
- Metadata observations.
- Remediation recommendations.

Sensitive values should be masked to prevent
additional information exposure.

## Proposed Supported File Formats

| File Category | Example Formats |
|---|---|
| Source Code | .py, .cpp, .java, .js |
| Web Files | .html, .css, .php |
| Configuration Files | .json, .xml, .yaml, .ini |
| Environment Files | .env |
| Text Documents | .txt, .md, .csv |
| PDF Documents | .pdf |
| Project Archives | .zip |
| Log Files | .log |

Scanning coverage depends on the extraction
capabilities implemented for each file format.

## Proposed User Interface

The LeakLens interface is organized into three
major sections:

### Dashboard

Displays the overall security assessment summary
and severity-based statistics.

### Project Scanner

Provides file upload functionality and initiates
automated security scanning.

### Security Findings

Displays detailed information about detected
security risks, affected files, severity levels,
and recommended corrective actions.

## Project Development Methodology

```text
Requirement Analysis
          |
          v
System Architecture Design
          |
          v
Technology Selection
          |
          v
Backend Development
          |
          v
Secret Detection Implementation
          |
          v
Frontend Development
          |
          v
Report Generation
          |
          v
System Testing
          |
          v
Documentation and Deployment
```

## Security Considerations

The application should incorporate appropriate
security measures during its development.

Important considerations include:

- Validate uploaded files.
- Restrict maximum file sizes.
- Prevent unsafe ZIP archive extraction.
- Avoid executing uploaded source code.
- Protect temporary files.
- Mask detected confidential values.
- Prevent unauthorized file access.
- Handle unsupported formats appropriately.
- Avoid exposing sensitive information in logs.
- Provide clear error messages.
- Use synthetic credentials during testing.

## Expected Outcomes

- Automated identification of potentially exposed secrets.
- Reduced manual effort in file security analysis.
- Improved awareness of accidental data leakage.
- Structured severity-based security findings.
- Convenient analysis of multiple project files.
- User-friendly presentation of security results.
- Downloadable security assessment reports.
- Improved secure software development practices.

## Practical Activities

- Identification of the project problem statement.
- Analysis of sensitive information exposure risks.
- Definition of project objectives.
- Preparation of functional requirements.
- Preparation of non-functional requirements.
- Selection of the proposed technology stack.
- Design of the system architecture.
- Identification of major application modules.
- Planning of the security detection workflow.
- Design of the security dashboard structure.
- Planning of automated PDF report generation.
- Identification of secure file handling requirements.

## Learning Outcomes

- Understood project requirement analysis.
- Learned modular application architecture design.
- Identified suitable cybersecurity detection techniques.
- Understood the importance of secure file processing.
- Developed knowledge of security dashboard planning.
- Understood the integration of pattern matching
  and entropy analysis.
- Learned risk classification and reporting concepts.
- Established a development plan for LeakLens.

## Conclusion

The thirtieth day of industrial training focused
on project planning, requirement analysis, technology
selection, and system architecture design for LeakLens.

The proposed system combines automated file scanning,
regular expression-based secret detection, entropy
analysis, metadata inspection, severity classification,
and structured PDF reporting.

The project architecture establishes a foundation
for developing an automated cybersecurity application
that helps developers and organizations identify
potentially sensitive information before sharing
or publishing their files and software projects.
