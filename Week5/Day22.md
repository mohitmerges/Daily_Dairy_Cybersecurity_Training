
# Day 22 – URL and HTTP Request Analysis

**Date:** 21 July 2026  
**Domain:** Cybersecurity  
**Organization:** Novem Controls, Mohali

## Objective

To understand URL structure, HTTP requests and responses,
HTTP headers, and techniques used to identify potential
security risks in web communication.

## Topics Covered

- Introduction to URL
- Components of a URL
- HTTP Request Structure
- HTTP Response Structure
- HTTP Headers
- Query Parameters
- Browser Developer Tools
- HTTP Request Analysis using Curl
- Sensitive Information Exposure
- Secure Web Communication

## Concepts Learned

### 1. Introduction to URL

URL stands for Uniform Resource Locator. It specifies
the address of a resource available on a network
or the internet.

Example:

https://example.com/login?user=demo

A URL contains different components that identify
the protocol, server, resource location, and
additional request parameters.

### 2. Components of a URL

| Component | Example | Description |
|---|---|---|
| Protocol | https | Communication protocol |
| Domain | example.com | Website domain name |
| Port | 443 | Communication endpoint |
| Path | /login | Resource location |
| Query Parameter | user=demo | Additional request information |
| Fragment | #section | Specific location within a document |

Understanding URL components helps identify
suspicious links and insecure data transmission.

### 3. HTTP Request

An HTTP request is a message sent by a client
to a web server to retrieve information or
perform a specific operation.

An HTTP request generally consists of:

- Request method.
- Request path.
- HTTP version.
- Request headers.
- Optional request body.

Example:

```http
GET /index.html HTTP/1.1
Host: example.com
User-Agent: Mozilla/5.0
Accept: text/html
Connection: close
```

### 4. HTTP Response

An HTTP response is a message returned by the
server after processing a client's request.

An HTTP response consists of:

- HTTP version.
- Status code.
- Response headers.
- Optional response body.

Example:

```http
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 1250
Connection: close
```

### 5. HTTP Request Headers

HTTP request headers provide additional
information about the client and requested resource.

| Header | Purpose |
|---|---|
| Host | Specifies the destination host |
| User-Agent | Identifies the client application |
| Accept | Specifies acceptable response formats |
| Authorization | Provides authentication credentials |
| Cookie | Sends stored cookie information |
| Content-Type | Specifies the request body format |
| Referer | Identifies the referring resource |
| Origin | Identifies the origin of a request |

### 6. HTTP Response Headers

| Header | Purpose |
|---|---|
| Content-Type | Specifies the response content format |
| Content-Length | Specifies the content length |
| Server | May provide server software information |
| Set-Cookie | Instructs the browser to store a cookie |
| Location | Specifies a redirection destination |
| Cache-Control | Controls response caching |
| Content-Security-Policy | Defines permitted content sources |
| Strict-Transport-Security | Enforces HTTPS usage in supported browsers |

Security headers help protect web applications
against various browser-based security risks.

### 7. GET and POST Requests

| GET | POST |
|---|---|
| Generally retrieves information | Generally submits information |
| Parameters are often included in the URL | Data is commonly included in the request body |
| May appear in browser history | Body is not normally stored in browser history |
| Intended for safe retrieval operations | Used for processing or modifying information |

Both methods require HTTPS when transmitting
confidential information.

Using POST alone does not encrypt sensitive data.

### 8. Query Parameters

Query parameters provide additional information
to a web application through a URL.

Example:

```text
https://example.com/search?category=security&page=1
```

Sensitive information should not be included
in URL query parameters because URLs may be
recorded in:

- Browser history.
- Server access logs.
- Application monitoring systems.
- Proxy server logs.
- Analytics systems.
- Referrer information.

### 9. Browser Developer Tools

Modern web browsers provide built-in developer
tools for examining web application behavior.

Important sections include:

| Section | Purpose |
|---|---|
| Elements | Examines HTML and CSS |
| Console | Displays application messages and errors |
| Network | Monitors HTTP requests and responses |
| Sources | Displays client-side source files |
| Application | Examines cookies and browser storage |
| Security | Provides connection security information |

The Network tab is useful for understanding
client-server communication and identifying
potential information exposure.

### 10. HTTP Analysis Using Curl

Curl is a command-line utility used to transfer
data and examine HTTP communication.

Retrieving a web page:

```bash
curl https://example.com
```

Displaying HTTP response headers:

```bash
curl -I https://example.com
```

Displaying headers along with response content:

```bash
curl -i https://example.com
```

Displaying detailed communication information:

```bash
curl -v https://example.com
```

These commands help examine server responses,
HTTP headers, and communication behavior.

### 11. HTTP Request and Response Workflow

```text
       User / Web Browser
               |
               v
       Generate HTTP Request
               |
               v
       Send Request to Server
               |
               v
       Server Processes Request
               |
               v
       Generate HTTP Response
               |
               v
       Browser Receives Response
               |
               v
       Display Requested Content
```

### 12. Sensitive Information Exposure

Web requests, responses, application files,
and server logs may accidentally expose
confidential information.

Examples include:

- API keys.
- Authentication tokens.
- Session identifiers.
- Hardcoded passwords.
- Database credentials.
- Personal information.
- Internal server addresses.
- Confidential application configurations.

Such information should be protected, masked,
and excluded from unnecessary logs and
publicly accessible resources.

### 13. HTTP Analysis and LeakLens

HTTP request analysis helps developers understand
how information travels between the frontend
and backend of a web application.

These concepts are relevant to LeakLens for:

- Handling file upload requests.
- Validating submitted files.
- Processing uploaded project archives.
- Returning security scan results.
- Displaying detected security findings.
- Managing downloadable PDF reports.
- Preventing unnecessary disclosure of sensitive data.
- Secure communication between frontend and backend.

### 14. Web Communication Security Practices

- Use HTTPS for confidential communication.
- Avoid including passwords and tokens in URLs.
- Validate all incoming request data.
- Protect authentication credentials.
- Implement appropriate security headers.
- Avoid exposing unnecessary server information.
- Restrict access to sensitive application resources.
- Mask confidential information in application logs.
- Regularly review HTTP requests and responses.
- Implement secure file upload mechanisms.

## Practical Activities

- Study of URL structure and components.
- Understanding HTTP request and response formats.
- Examination of HTTP request headers.
- Study of HTTP response headers.
- Comparison of GET and POST requests.
- Exploring browser developer tools.
- Understanding HTTP analysis using Curl.
- Study of query parameter security risks.
- Understanding sensitive information exposure.
- Exploring secure web communication practices.

## Tools and Technologies Studied

- Google Chrome Developer Tools
- Web Browser
- Curl
- Linux Terminal
- HTTP and HTTPS
- HTML
- Network Analysis Utilities

## Learning Outcomes

- Understood the structure and components of URLs.
- Learned HTTP request and response formats.
- Understood common HTTP headers.
- Learned the differences between GET and POST.
- Developed knowledge of browser developer tools.
- Understood basic HTTP analysis using Curl.
- Identified security risks associated with
  sensitive information in URLs and requests.
- Learned secure client-server communication practices.
- Understood the relevance of HTTP communication
  in automated security scanning applications.

## Conclusion

The twenty-second day of industrial training focused
on URL structure, HTTP request and response analysis,
web communication, and sensitive information exposure.

The session helped me understand how web applications
exchange information and how improper data handling
can introduce cybersecurity risks.

These concepts provided a useful foundation for
the LeakLens project, particularly in developing
file upload functionality, backend communication,
security result processing, and downloadable
security reports.
