
# Day 21 – Web Security Fundamentals

**Date:** 20 July 2026  
**Domain:** Cybersecurity  
**Organization:** Novem Controls, Mohali

## Objective

To understand web application architecture, web security
fundamentals, common web vulnerabilities, and techniques
used to protect web applications and sensitive information.

## Topics Covered

- Introduction to Web Security
- Web Application Architecture
- Client-Server Communication
- HTTP and HTTPS
- HTTP Request Methods
- HTTP Status Codes
- Cookies and Sessions
- Authentication and Authorization
- OWASP Top 10
- Web Security Best Practices

## Concepts Learned

### 1. Introduction to Web Security

Web security refers to the techniques and mechanisms
used to protect websites, web applications, servers,
and user information against cybersecurity threats.

Its primary objective is to maintain confidentiality,
integrity, and availability of web resources.

### 2. Web Application Architecture

A web application generally consists of three
major components:

- Frontend: User interface and client-side functionality.
- Backend: Server-side processing and application logic.
- Database: Storage and management of application data.

```text
       Client / Browser
              |
              v
        HTTP / HTTPS
              |
              v
          Web Server
              |
              v
      Application Backend
              |
              v
           Database
```

### 3. Client-Server Communication

The client sends an HTTP request to the server.

The server processes the request and returns an
HTTP response containing the requested information
or an appropriate status message.

### 4. HTTP and HTTPS

HTTP stands for Hypertext Transfer Protocol.

HTTPS is the secure version of HTTP that uses
TLS to protect communication between clients
and servers.

| HTTP | HTTPS |
|---|---|
| Generally uses port 80 | Generally uses port 443 |
| Communication is unencrypted | Communication is encrypted |
| Provides no transport-level confidentiality | Protects data in transit |
| Does not authenticate the server using TLS | Supports server authentication using certificates |

### 5. HTTP Request Methods

| Method | Purpose |
|---|---|
| GET | Retrieves information |
| POST | Submits data for processing |
| PUT | Creates or replaces a resource |
| PATCH | Partially updates a resource |
| DELETE | Removes a resource |
| HEAD | Retrieves response headers without the response body |
| OPTIONS | Identifies supported communication options |

### 6. HTTP Status Codes

| Status Code | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 301 | Moved Permanently |
| 302 | Found |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 429 | Too Many Requests |
| 500 | Internal Server Error |
| 503 | Service Unavailable |

### 7. Cookies and Sessions

Cookies are small pieces of information stored
by a web browser.

Sessions help web applications maintain user-specific
information across multiple requests.

Common security mechanisms for cookies include:

- Secure attribute.
- HttpOnly attribute.
- SameSite attribute.
- Appropriate expiration settings.
- Secure session identifiers.

Poor session management can lead to unauthorized
access and session hijacking.

### 8. Authentication and Authorization

Authentication verifies the identity of a user.

Authorization determines which application resources
and operations the authenticated user is permitted
to access.

Secure web applications should implement appropriate
authentication and access control mechanisms.

### 9. Introduction to OWASP

OWASP stands for Open Worldwide Application
Security Project.

It provides resources, guidelines, tools, and
security awareness material for improving
application security.

The OWASP Top 10 highlights major categories
of web application security risks.

### 10. Common Web Application Vulnerabilities

| Vulnerability | Description |
|---|---|
| SQL Injection | Untrusted input interferes with database queries |
| Cross-Site Scripting | Injection of malicious scripts into web content |
| Broken Access Control | Unauthorized access to restricted resources |
| Cryptographic Failures | Inadequate protection of sensitive information |
| Security Misconfiguration | Insecure application or server settings |
| Authentication Failures | Weak identity verification mechanisms |
| Sensitive Data Exposure | Unintended disclosure of confidential information |
| Insecure Design | Security weaknesses in application architecture |
| SSRF | Unintended server-side requests to other resources |

These vulnerabilities may lead to unauthorized
access, data leakage, and compromised applications.

### 11. Sensitive Information Exposure

Web applications may accidentally expose confidential
information through source code, configuration files,
application logs, or insecure API responses.

Common examples include:

- Hardcoded passwords.
- API keys.
- Authentication tokens.
- Database credentials.
- Private keys.
- Environment variables.
- Internal server information.
- Confidential document metadata.

Developers should avoid storing sensitive information
directly inside publicly accessible application files.

Automated security scanning can help identify
potential exposures before application deployment.

### 12. File Upload Security

Many web applications allow users to upload
documents, images, source code, and ZIP archives.

Improper file upload handling may introduce
security risks such as:

- Uploading malicious files.
- Unauthorized file execution.
- Exposure of confidential information.
- Excessive resource consumption.
- Unsafe archive extraction.
- Access to restricted file system locations.

Recommended protection measures include:

- Validate uploaded file types.
- Restrict maximum file sizes.
- Generate safe file names.
- Prevent unauthorized file execution.
- Validate archive extraction paths.
- Restrict access to uploaded files.
- Remove temporary files after processing.

These concepts are particularly relevant to
web-based file security scanning applications.

### 13. Web Security Assessment Workflow

```text
Define Assessment Scope
          |
          v
Understand Web Architecture
          |
          v
Analyze Application Requests
          |
          v
Identify Potential Vulnerabilities
          |
          v
Verify Security Findings
          |
          v
Classify Security Risks
          |
          v
Generate Security Report
          |
          v
Apply Remediation Measures
```

### 14. Web Security Best Practices

- Use HTTPS for secure communication.
- Validate and sanitize user input.
- Implement secure authentication.
- Apply appropriate access controls.
- Avoid hardcoded credentials.
- Protect sensitive configuration files.
- Update application dependencies regularly.
- Configure secure HTTP response headers.
- Implement secure file upload mechanisms.
- Monitor application logs.
- Perform regular authorized security assessments.
- Use automated sensitive data detection tools.

## Practical Activities

- Study of web application architecture.
- Understanding client-server communication.
- Comparison of HTTP and HTTPS protocols.
- Study of HTTP request methods and status codes.
- Understanding cookies and session management.
- Exploring common web application vulnerabilities.
- Study of OWASP security concepts.
- Understanding sensitive information exposure.
- Exploring secure file upload mechanisms.
- Understanding web application security practices.

## Tools and Technologies Studied

- Web Browser
- Browser Developer Tools
- HTML
- HTTP and HTTPS
- Curl
- OWASP Resources
- Web Application Security Utilities

## Learning Outcomes

- Understood the fundamentals of web security.
- Learned web application architecture.
- Understood client-server communication.
- Learned HTTP request methods and status codes.
- Understood cookies and session management.
- Developed knowledge of common web vulnerabilities.
- Understood the importance of OWASP guidelines.
- Identified risks associated with sensitive data exposure.
- Learned secure file upload practices.
- Understood basic web application protection mechanisms.

## Conclusion

The twenty-first day of industrial training focused
on web application security, communication protocols,
common vulnerabilities, and sensitive information
protection.

The session helped me understand how insecure
application configurations and improper data handling
can introduce significant cybersecurity risks.

These concepts provided a foundation for developing
LeakLens, particularly its web-based interface,
secure file upload mechanism, automated sensitive
information detection, and security reporting features.
