
# Day 27 – Web Vulnerabilities

**Date:** 28 July 2026  
**Domain:** Cybersecurity  
**Organization:** Novem Controls, Mohali

## Objective

To understand common web application vulnerabilities,
their causes, potential security impacts, and preventive
measures used to protect applications and sensitive data.

## Topics Covered

- Introduction to Web Vulnerabilities
- SQL Injection
- Cross-Site Scripting (XSS)
- Cross-Site Request Forgery (CSRF)
- Broken Access Control
- Security Misconfiguration
- Directory Traversal
- Insecure File Upload
- Sensitive Data Exposure
- Vulnerability Prevention Techniques

## Concepts Learned

### 1. Web Application Vulnerabilities

A web application vulnerability is a weakness in
application design, implementation, or configuration
that may allow unauthorized access, information
disclosure, or modification of application resources.

Common causes include:

- Improper input validation.
- Weak authentication mechanisms.
- Incorrect access controls.
- Insecure application configurations.
- Outdated software dependencies.
- Improper handling of sensitive information.
- Insecure file processing mechanisms.

### 2. SQL Injection

SQL Injection is a vulnerability that occurs when
untrusted user input interferes with database queries.

Potential consequences include:

- Unauthorized database access.
- Sensitive information disclosure.
- Unauthorized modification of records.
- Loss of database integrity.

Prevention techniques include:

- Using parameterized queries.
- Validating user input.
- Restricting database privileges.
- Avoiding dynamic query construction using user input.

### 3. Cross-Site Scripting (XSS)

Cross-Site Scripting is a vulnerability that allows
untrusted scripts to execute within a user's browser
through vulnerable web applications.

| Type | Description |
|---|---|
| Stored XSS | Malicious content is stored by the application |
| Reflected XSS | Untrusted input is reflected in an application response |
| DOM-Based XSS | Vulnerability occurs in client-side JavaScript processing |

Prevention techniques include:

- Context-appropriate output encoding.
- Input validation.
- Safe DOM manipulation.
- Content Security Policy.
- Avoiding unsafe rendering of user-provided content.

### 4. Cross-Site Request Forgery (CSRF)

CSRF is a vulnerability that may cause an authenticated
user's browser to perform unintended actions on a
web application.

Prevention techniques include:

- Using CSRF protection tokens.
- Configuring SameSite cookies.
- Validating request origins.
- Requiring additional verification for sensitive operations.

### 5. Broken Access Control

Broken access control occurs when an application
fails to properly enforce user permissions.

Potential consequences include:

- Unauthorized access to confidential files.
- Unauthorized modification of application data.
- Privilege escalation.
- Access to restricted administrative functionality.
- Unauthorized access to other users' reports.

Preventive measures include server-side authorization,
role-based access control, and least-privilege policies.

### 6. Security Misconfiguration

Security misconfiguration occurs when applications,
servers, or services are configured insecurely.

Common examples include:

- Default credentials.
- Enabled debugging mode in production.
- Unnecessary network services.
- Excessive file permissions.
- Publicly accessible configuration files.
- Detailed error messages containing internal information.
- Improper security header configuration.

Regular security audits and secure deployment practices
help reduce configuration-related vulnerabilities.

### 7. Directory Traversal

Directory traversal is a vulnerability that occurs
when unsafe file path handling allows access to
resources outside an application's permitted directory.

Potential consequences include:

- Unauthorized file access.
- Exposure of system configuration files.
- Disclosure of confidential information.
- Unauthorized modification of files.

Prevention techniques include:

- Validating file paths.
- Resolving and checking canonical paths.
- Restricting access to designated directories.
- Using safe file handling mechanisms.
- Rejecting unauthorized file locations.

### 8. Insecure File Upload

Insecure file upload vulnerabilities occur when
applications fail to properly validate and handle
uploaded files.

Potential security risks include:

- Uploading malicious files.
- Unauthorized file execution.
- Excessive disk or memory consumption.
- Overwriting existing files.
- Unsafe ZIP archive extraction.
- Unauthorized access to uploaded information.

Recommended protection mechanisms include:

- File type validation.
- File size restrictions.
- Safe file name generation.
- Restricted upload directories.
- Prevention of uploaded file execution.
- Safe archive extraction.
- Temporary file cleanup.

### 9. ZIP Archive Security

ZIP archives may contain multiple files and
directories that require careful validation
before extraction.

Potential risks include:

- Unsafe archive paths.
- Excessive decompressed file sizes.
- Unexpected file types.
- Nested archives.
- Unauthorized file overwriting.

Safe archive processing should verify that extracted
files remain inside the designated processing directory.

Applications should also enforce limits on the number
and total decompressed size of archive contents.

These mechanisms are particularly important for
the LeakLens project because it processes uploaded
software project archives.

### 10. Sensitive Data Exposure

Sensitive data exposure occurs when confidential
information becomes accessible to unauthorized
individuals or systems.

Common examples include:

- Hardcoded passwords.
- API keys.
- Authentication tokens.
- Database connection strings.
- Private cryptographic keys.
- Personal information.
- Confidential document metadata.
- Environment configuration files.

Sensitive information may be exposed through
source code, application logs, public repositories,
documents, or insecure server responses.

### 11. Hardcoded Credentials

Hardcoded credentials are authentication values
stored directly inside application source code
or configuration files.

Illustrative example using synthetic data:

```python
username = "demo_user"
password = "DEMO_PASSWORD"
api_key = "DEMO_API_KEY"
```

Storing actual credentials directly inside source
code can increase the risk of accidental exposure.

Recommended alternatives include:

- Environment variables.
- Secure secret management systems.
- Restricted configuration files.
- Temporary authentication tokens.
- Regular credential rotation.

### 12. Vulnerability Classification

| Vulnerability | Illustrative Severity |
|---|---|
| Exposed private cryptographic key | Critical |
| SQL Injection | High |
| Broken Access Control | High |
| Exposed API credentials | High |
| Insecure File Upload | High |
| Cross-Site Scripting | Medium |
| Security Misconfiguration | Medium |
| Unnecessary Information Disclosure | Low |

Actual severity depends on the application context,
exploitability, exposure, and potential business impact.

### 13. Vulnerability Assessment Workflow

```text
Define Authorized Scope
          |
          v
Examine Application Architecture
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
Prepare Remediation Recommendations
          |
          v
Generate Security Report
          |
          v
Verify Security Improvements
```

### 14. Application in LeakLens

The concepts studied during this session are
important for developing LeakLens as a secure
web-based sensitive information detection system.

Relevant project requirements include:

- Validation of uploaded files.
- Safe ZIP archive processing.
- File size restrictions.
- Detection of hardcoded credentials.
- Regular expression-based secret detection.
- Entropy-based analysis.
- Sensitive metadata identification.
- Safe rendering of security findings.
- Masking of detected confidential values.
- Secure PDF report generation.
- Appropriate temporary file management.

LeakLens should identify potential information
exposure without introducing additional security
risks during file processing.

### 15. Web Vulnerability Prevention

- Validate and sanitize user input.
- Implement secure authentication mechanisms.
- Enforce server-side authorization.
- Use parameterized database queries.
- Apply appropriate output encoding.
- Configure secure HTTP headers.
- Restrict uploaded file sizes and types.
- Protect sensitive configuration files.
- Avoid exposing credentials in source code.
- Update software dependencies regularly.
- Perform authorized security assessments.
- Verify and remediate detected security findings.

## Practical Activities

- Study of common web application vulnerabilities.
- Understanding SQL Injection and its prevention.
- Exploring different types of Cross-Site Scripting.
- Studying CSRF protection mechanisms.
- Understanding broken access control.
- Examining security misconfiguration scenarios.
- Studying directory traversal vulnerabilities.
- Understanding insecure file upload risks.
- Exploring safe ZIP archive processing.
- Studying hardcoded credential detection.
- Understanding secure development requirements
  for the LeakLens project.

## Tools and Technologies Studied

- Burp Suite
- OWASP ZAP
- Browser Developer Tools
- Python
- HTML and JavaScript
- Regular Expressions
- File Validation Techniques
- ZIP Archive Processing
- OWASP Security Guidelines
- Visual Studio Code

## Learning Outcomes

- Understood common web application vulnerabilities.
- Learned the causes and impacts of SQL Injection.
- Understood Cross-Site Scripting and CSRF.
- Developed knowledge of access control weaknesses.
- Identified security misconfiguration risks.
- Understood directory traversal vulnerabilities.
- Learned secure file upload mechanisms.
- Understood safe ZIP archive processing.
- Identified risks associated with hardcoded credentials.
- Learned vulnerability severity classification.
- Developed knowledge of secure application development.
- Understood security requirements for LeakLens.

## Conclusion

The twenty-seventh day of industrial training focused
on common web application vulnerabilities, sensitive
information exposure, and secure development practices.

The session helped me understand how insecure input
handling, improper access controls, and unsafe file
processing can introduce significant cybersecurity risks.

These concepts provided an important foundation for
the development of LeakLens, particularly its file
validation mechanism, safe archive processing,
automated secret detection, security findings dashboard,
and secure report generation.
