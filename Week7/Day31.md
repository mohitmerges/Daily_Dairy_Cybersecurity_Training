
# Day 31 – LeakLens Backend Development and Secret Detection Engine

**Date:** 3 August 2026  
**Domain:** Cybersecurity  
**Organization:** Novem Controls, Mohali  
**Project Name:** LeakLens

## Objective

To develop the backend architecture of LeakLens and
implement automated file processing, regular expression-based
secret detection, entropy analysis, and security risk
classification mechanisms.

## Topics Covered

- Backend Development using Python
- Flask Application Architecture
- File Upload and Validation
- ZIP Archive Processing
- Automated File Content Analysis
- Regular Expression-Based Secret Detection
- Shannon Entropy Analysis
- PDF Content Extraction
- Security Severity Classification
- Backend Error Handling

## Project Development

### 1. Backend Architecture

The backend acts as the core processing component
of LeakLens.

It receives uploaded files, extracts readable
information, applies security detection rules,
and returns structured security findings to
the frontend.

Major backend responsibilities include:

- Receiving uploaded files.
- Validating file formats and sizes.
- Processing individual files and archives.
- Extracting readable file contents.
- Detecting potentially sensitive information.
- Performing entropy analysis.
- Classifying security findings.
- Returning structured scan results.

### 2. Python Libraries and Modules

| Module | Purpose |
|---|---|
| Flask | Web application and backend communication |
| os | File and directory management |
| re | Regular expression-based secret detection |
| math | Shannon entropy calculation |
| zipfile | ZIP archive processing |
| pathlib | File path management |
| tempfile | Temporary file management |
| json | Structured security result processing |
| datetime | Scan date and time management |

### 3. Flask Application Structure

Flask provides a lightweight framework for
developing web-based Python applications.

Illustrative backend initialization:

```python
from flask import Flask, render_template

app = Flask(__name__)

@app.route("/")
def index():
    return render_template("index.html")

if __name__ == "__main__":
    app.run()
```

The Flask backend establishes communication
between the user interface and the security
scanning engine.

### 4. File Upload and Validation

The file upload mechanism allows users to submit
individual files or complete software project
archives.

Important validation requirements include:

- Checking whether a file has been selected.
- Validating supported file formats.
- Restricting maximum upload sizes.
- Generating safe file names.
- Preventing unauthorized file access.
- Handling invalid or corrupted files.
- Preventing execution of uploaded source code.

### 5. Supported File Categories

| Category | Example Formats |
|---|---|
| Python Source Code | .py |
| C and C++ Source Code | .c, .cpp |
| Java Source Code | .java |
| JavaScript Files | .js |
| Web Files | .html, .css |
| Configuration Files | .json, .xml, .yaml, .ini |
| Environment Files | .env |
| Text Documents | .txt, .md |
| Log Files | .log |
| PDF Documents | .pdf |
| ZIP Archives | .zip |

Each file format requires an appropriate
content extraction and processing mechanism.

### 6. ZIP Archive Processing

ZIP archive processing allows the application
to examine multiple files contained within a
software project.

Python provides the zipfile module for reading
and processing ZIP archives.

Illustrative archive inspection:

```python
import zipfile

with zipfile.ZipFile("sample_project.zip", "r") as archive:
    for filename in archive.namelist():
        print(filename)
```

Security considerations include:

- Preventing unsafe archive paths.
- Restricting decompressed file sizes.
- Limiting the number of archive entries.
- Handling corrupted archives.
- Avoiding unauthorized file overwriting.
- Preventing excessive resource consumption.

### 7. Secret Detection Engine

The secret detection engine is responsible for
identifying potentially sensitive information
inside uploaded files.

Common detection categories include:

| Secret Type | Description |
|---|---|
| Hardcoded Password | Password stored directly in source code |
| API Key | Credential used to access application services |
| Access Token | Token used for authenticated access |
| Private Key | Confidential cryptographic key |
| Database Credentials | Authentication details for databases |
| Email Address | Potentially sensitive contact information |
| Connection String | Information used to connect to external services |

The detection engine uses predefined patterns
to identify possible security findings.

### 8. Regular Expression-Based Detection

Regular expressions are used to identify
specific sensitive information patterns
within file contents.

Illustrative implementation using synthetic data:

```python
import re

patterns = {
    "Hardcoded Password":
        r'(?i)password\s*=\s*["\'][^"\']+["\']',

    "API Key":
        r'(?i)api[_-]?key\s*=\s*["\'][^"\']+["\']',

    "Access Token":
        r'(?i)token\s*=\s*["\'][^"\']+["\']',

    "Email Address":
        r'[\w.+-]+@[\w.-]+\.[a-zA-Z]{2,}'
}

content = """
password = "DEMO_PASSWORD"
api_key = "DEMO_API_KEY"
token = "DEMO_ACCESS_TOKEN"
email = "demo@example.com"
"""

for secret_type, pattern in patterns.items():
    matches = re.findall(pattern, content)

    if matches:
        print(secret_type, "- Potential finding detected")
```

Illustrative output:

```text
Hardcoded Password - Potential finding detected
API Key - Potential finding detected
Access Token - Potential finding detected
Email Address - Potential finding detected
```

These findings indicate possible sensitive
information exposure and require verification.

### 9. Shannon Entropy Analysis

Entropy analysis measures the randomness
or unpredictability of a string.

Randomly generated credentials, authentication
tokens, and API keys may contain relatively
high entropy values.

The Shannon entropy formula is:

H = -sum(p(x) * log2(p(x)))

Where:

- H represents Shannon entropy.
- p(x) represents character probability.
- log2 represents the base-2 logarithm.

Illustrative Python implementation:

```python
import math

def calculate_entropy(value):
    if not value:
        return 0

    entropy = 0

    for character in set(value):
        probability = value.count(character) / len(value)
        entropy -= probability * math.log2(probability)

    return entropy

print(round(calculate_entropy("aaaaaaaa"), 2))
print(round(calculate_entropy("aB9xK2mQ"), 2))
```

Illustrative output:

```text
0.0
3.0
```

A higher entropy value may indicate a potentially
random string, but entropy alone does not establish
that the value is a valid secret.

### 10. File Content Scanning

The scanning engine examines readable file
contents and applies predefined detection rules.

Illustrative file scanning function:

```python
def scan_content(content, filename):
    findings = []

    for secret_type, pattern in patterns.items():
        for match in re.finditer(pattern, content):
            line_number = content.count(
                "\n", 0, match.start()
            ) + 1

            findings.append({
                "file": filename,
                "type": secret_type,
                "line": line_number
            })

    return findings
```

The function records the affected file,
detected secret category, and line number
without directly exposing confidential values.

### 11. PDF Document Analysis

PDF documents may contain sensitive information
within their readable text and document properties.

Potentially exposed information includes:

- Passwords.
- API credentials.
- Email addresses.
- Confidential text.
- Author information.
- Internal organizational details.
- Document metadata.

PDF content extraction allows readable document
text to be examined using the same detection
mechanisms applied to text-based files.

Image-only PDFs may require additional extraction
techniques such as OCR, which are outside basic
text extraction functionality.

### 12. Security Severity Classification

Detected security findings are categorized
according to their potential security impact.

| Finding | Illustrative Severity |
|---|---|
| Potential private key exposure | Critical |
| Hardcoded password | High |
| API key | High |
| Authentication token | High |
| Database credentials | High |
| Suspicious high-entropy string | Medium |
| Sensitive configuration information | Medium |
| Email address | Low |
| Unnecessary file metadata | Low |

Illustrative classification function:

```python
def classify_severity(secret_type):
    severity_map = {
        "Private Key": "Critical",
        "Hardcoded Password": "High",
        "API Key": "High",
        "Access Token": "High",
        "Database Credentials": "High",
        "High Entropy": "Medium",
        "Email Address": "Low"
    }

    return severity_map.get(secret_type, "Medium")
```

The classification helps prioritize findings
according to their potential security impact.

### 13. Structured Security Findings

Each security finding can be represented using
a structured data format.

Illustrative JSON result:

```json
{
    "file": "config.py",
    "type": "API Key",
    "severity": "High",
    "line": 12,
    "recommendation": "Verify, revoke and rotate the exposed key."
}
```

Structured results allow the frontend to display
security findings consistently and support
automated report generation.

### 14. Backend Processing Workflow

```text
Start
  |
  v
Receive Uploaded File
  |
  v
Validate File Type and Size
  |
  v
Identify File Format
  |
  v
Process File or ZIP Archive
  |
  v
Extract Readable Content
  |
  v
Apply Secret Detection Rules
  |
  v
Perform Entropy Analysis
  |
  v
Identify Security Findings
  |
  v
Classify Risk Severity
  |
  v
Generate Structured Results
  |
  v
Return Results to Frontend
  |
  v
End
```

### 15. Backend Error Handling

Reliable error handling is necessary to prevent
unexpected application failures during scanning.

Important error scenarios include:

- Empty file uploads.
- Unsupported file formats.
- Corrupted ZIP archives.
- Invalid PDF documents.
- Excessively large files.
- File reading errors.
- Encoding-related errors.
- Unsafe archive paths.
- Unexpected processing failures.

The application should return understandable
error messages without exposing internal
configuration details or confidential information.

### 16. Illustrative Test Cases

| Test Case | Input | Expected Result |
|---|---|---|
| TC01 | Text file containing a demo password | Password finding |
| TC02 | Python file containing a demo API key | API key finding |
| TC03 | ZIP archive containing source files | Scan supported files |
| TC04 | PDF containing readable sensitive text | Detect matching patterns |
| TC05 | File without sensitive patterns | No matching findings |
| TC06 | Corrupted ZIP archive | Appropriate error message |
| TC07 | File exceeding upload limit | Reject oversized file |
| TC08 | Suspicious high-entropy string | Potential entropy finding |

These test cases define expected behavior.
Actual results should be recorded after execution.

## Security Considerations

- Never execute uploaded source code.
- Validate all uploaded files.
- Prevent unsafe archive extraction.
- Restrict resource consumption.
- Protect temporary files.
- Avoid logging detected secret values.
- Mask confidential information in results.
- Use synthetic credentials during testing.
- Verify potential security findings.
- Remove temporary files after processing.

## Practical Activities

- Planning and developing the Python backend.
- Understanding Flask application initialization.
- Designing the file upload mechanism.
- Studying file validation techniques.
- Implementing regular expression detection rules.
- Developing Shannon entropy calculation logic.
- Designing individual file scanning functionality.
- Exploring ZIP archive processing.
- Studying PDF content extraction.
- Designing security severity classification.
- Preparing structured security findings.
- Preparing backend test cases.

## Tools and Technologies Used

- Python
- Flask
- Regular Expressions
- Shannon Entropy
- Zipfile Module
- OS Module
- Math Module
- JSON
- Visual Studio Code
- Git
- GitHub

## Learning Outcomes

- Understood Python-based backend development.
- Learned Flask application architecture.
- Developed knowledge of secure file handling.
- Understood ZIP archive processing.
- Learned regular expression-based secret detection.
- Understood Shannon entropy implementation.
- Developed knowledge of automated file scanning.
- Learned PDF content analysis concepts.
- Understood security severity classification.
- Learned structured security result generation.
- Developed knowledge of backend error handling.

## Conclusion

The thirty-first day of industrial training focused
on the backend development and security scanning
mechanisms of LeakLens.

The development activities covered file processing,
regular expression-based secret detection, Shannon
entropy analysis, and security severity classification.

The backend design provides the foundation for
integrating automated security findings with the
frontend dashboard and downloadable PDF reporting
functionality.

The project demonstrates the practical application
of cybersecurity concepts, Python programming,
pattern matching, and automated security analysis
in identifying potential sensitive information
exposure.
