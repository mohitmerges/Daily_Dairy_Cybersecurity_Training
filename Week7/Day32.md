
# Day 32 – LeakLens Frontend Development and Security Dashboard

**Date:** 4 August 2026  
**Domain:** Cybersecurity  
**Organization:** Novem Controls, Mohali  
**Project Name:** LeakLens

## Objective

To develop the frontend interface of LeakLens,
integrate the backend security scanning engine,
design an interactive security dashboard, and
implement file metadata analysis functionality.

## Topics Covered

- Frontend Development
- HTML and CSS
- JavaScript
- Dashboard Design
- Frontend and Backend Integration
- File Upload Interface
- Security Findings Visualization
- File Metadata Analysis
- Severity-Based Classification
- User Interface and User Experience

## Project Development

### 1. Frontend Architecture

The frontend provides an interface through which
users can interact with the LeakLens security
scanning engine.

The major responsibilities of the frontend include:

- Providing file upload functionality.
- Initiating automated security scans.
- Displaying scan progress and status.
- Presenting detected security findings.
- Displaying severity-based statistics.
- Presenting file metadata information.
- Providing PDF report download functionality.
- Displaying appropriate error messages.

### 2. Frontend Technologies

| Technology | Purpose |
|---|---|
| HTML | Defines the webpage structure |
| CSS | Provides styling and responsive layouts |
| JavaScript | Handles dynamic user interactions |
| Flask Templates | Connects frontend with Python backend |
| JSON | Transfers structured security findings |
| CSS Grid | Organizes dashboard components |
| Flexbox | Manages responsive interface layouts |

### 3. User Interface Design

The LeakLens interface is organized into three
primary sections:

#### Dashboard

Provides an overview of the security assessment,
including total scanned files, detected findings,
and severity-based statistics.

#### Project Scanner

Allows users to upload individual files or ZIP
archives and initiate automated security analysis.

#### Security Findings

Displays detailed information about detected
security risks, affected files, severity levels,
and remediation recommendations.

### 4. Navigation Sidebar

The navigation sidebar provides convenient access
to different application sections.

```text
+-----------------------------+
|         LeakLens            |
|      SECURITY PLATFORM      |
+-----------------------------+
|                             |
| Dashboard                   |
| Project Scanner             |
| Security Findings           |
|                             |
+-----------------------------+
```

A consistent navigation structure improves
application usability and accessibility.

### 5. Security Dashboard Design

The dashboard presents important security
assessment statistics in an organized format.

Proposed dashboard components include:

- Total scanned files.
- Total security findings.
- Critical severity findings.
- High severity findings.
- Medium severity findings.
- Low severity findings.
- Recent scan information.
- Security assessment summary.

Illustrative dashboard layout:

```text
+-------------------------------------------+
|           LEAKLENS DASHBOARD              |
+-------------------------------------------+
| Files Scanned     | Total Findings        |
|      25           |       12              |
+-------------------------------------------+
| Critical | High   | Medium  | Low         |
|    2     |   4    |    3    |  3          |
+-------------------------------------------+
|                                           |
|         SECURITY FINDINGS TABLE           |
|                                           |
+-------------------------------------------+
|          Download Security Report         |
+-------------------------------------------+
```

The displayed values are illustrative and
represent the proposed dashboard structure.

### 6. Severity-Based Visual Classification

Different colors are used to distinguish
security severity levels.

| Severity | Color | Description |
|---|---|---|
| Critical | Red | Immediate security attention |
| High | Orange | Significant security risk |
| Medium | Yellow | Requires investigation |
| Low | Green | Minor security observation |

Illustrative CSS implementation:

```css
.critical {
    color: #dc2626;
    font-weight: bold;
}

.high {
    color: #ea580c;
    font-weight: bold;
}

.medium {
    color: #ca8a04;
    font-weight: bold;
}

.low {
    color: #16a34a;
    font-weight: bold;
}
```

Severity labels should accompany colors so that
users can understand findings without relying
only on color differences.

### 7. File Upload Interface

The file upload interface allows users to select
individual files and ZIP archives for analysis.

Illustrative HTML implementation:

```html
<form method="POST"
      enctype="multipart/form-data">

    <label>Select a file for security scanning</label>

    <input type="file"
           name="file"
           required>

    <button type="submit">
        Start Security Scan
    </button>

</form>
```

The interface should provide clear instructions
about supported file formats, upload restrictions,
and scan status.

Backend validation remains necessary regardless
of frontend file selection restrictions.

### 8. Frontend and Backend Integration

The frontend communicates with the Python
backend to submit files and retrieve security
scan results.

```text
User Selects File
        |
        v
Frontend Upload Interface
        |
        v
HTTP Request
        |
        v
Flask Backend
        |
        v
Security Scanning Engine
        |
        v
Structured Security Results
        |
        v
Frontend Dashboard
```

The backend performs the security analysis,
while the frontend presents the results in
a structured and user-friendly format.

### 9. Security Findings Table

The security findings table displays detailed
information about potentially exposed sensitive
information.

Illustrative findings:

| File Name | Finding | Severity | Line |
|---|---|---|---|
| config.py | Hardcoded Password | High | 12 |
| settings.js | API Key | High | 24 |
| private.pem | Private Key | Critical | 1 |
| app.py | High Entropy String | Medium | 35 |
| report.pdf | Author Metadata | Low | N/A |

These entries represent synthetic examples
rather than verified scan results.

The table helps users identify affected files
and prioritize corrective actions.

### 10. File Metadata Analysis

Metadata refers to additional information
associated with a file.

File metadata may unintentionally disclose
information about individuals, organizations,
software applications, and internal systems.

Common metadata attributes include:

- File name.
- File extension.
- File size.
- File type.
- Last modification date.
- Document author.
- Document title.
- Document creation information.
- Application or software information.

### 11. Basic File Metadata Extraction

Python provides file management utilities that
can retrieve basic file properties.

Illustrative implementation:

```python
import os
from datetime import datetime

def extract_metadata(file_path):

    metadata = {
        "filename": os.path.basename(file_path),
        "extension": os.path.splitext(file_path)[1],
        "size": os.path.getsize(file_path),
        "modified": datetime.fromtimestamp(
            os.path.getmtime(file_path)
        ).strftime("%Y-%m-%d %H:%M:%S")
    }

    return metadata
```

Illustrative output:

```text
Filename: sample.txt
Extension: .txt
Size: 1024 bytes
Modified: 2026-08-04 10:30:00
```

File system timestamps may reflect upload or
extraction operations rather than the original
document history.

### 12. PDF Metadata Analysis

PDF documents may contain embedded metadata
that is not directly visible in the document.

Common PDF metadata fields include:

| Metadata Field | Description |
|---|---|
| Title | Document title |
| Author | Document creator or author |
| Subject | Document subject |
| Creator | Application used to create the document |
| Producer | Software used to generate the PDF |
| Creation Date | Recorded document creation timestamp |
| Modification Date | Recorded modification timestamp |

Such metadata may reveal potentially confidential
information when documents are publicly shared.

Metadata availability depends on the document
and its original creation process.

### 13. Metadata Security Findings

| Metadata Observation | Potential Risk |
|---|---|
| Author name | Personal information exposure |
| Internal organization name | Organizational information disclosure |
| Internal file path | Infrastructure information exposure |
| Software version | Technical information disclosure |
| Confidential document title | Sensitive information exposure |
| Document timestamps | Disclosure of document activity history |

Not every metadata field represents a security
risk. Its sensitivity depends on the document
context and intended distribution.

### 14. Sensitive Information Masking

Detected confidential values should not be
displayed completely in the dashboard.

For example:

```text
Original Value:
DEMO_SECRET_KEY_12345678

Masked Value:
DEMO****************
```

Illustrative Python implementation:

```python
def mask_secret(value):

    if len(value) <= 4:
        return "*" * len(value)

    return value[:4] + "*" * (len(value) - 4)
```

Masking helps reduce additional information
exposure through application interfaces
and security reports.

Highly sensitive values may require complete
redaction instead of partial masking.

### 15. Dynamic Security Statistics

Security findings can be counted according
to their severity levels.

Illustrative Python implementation:

```python
def generate_summary(findings):

    summary = {
        "Critical": 0,
        "High": 0,
        "Medium": 0,
        "Low": 0
    }

    for finding in findings:

        severity = finding.get("severity")

        if severity in summary:
            summary[severity] += 1

    return summary
```

Illustrative output:

```json
{
    "Critical": 2,
    "High": 4,
    "Medium": 3,
    "Low": 3
}
```

The generated summary can be used to update
dashboard statistics dynamically.

### 16. Security Recommendations

Each detected security finding should include
an appropriate remediation recommendation.

| Finding | Recommended Action |
|---|---|
| Hardcoded Password | Remove and reset the exposed password |
| API Key | Revoke and rotate the exposed key |
| Access Token | Invalidate and regenerate the token |
| Private Key | Revoke and replace the key |
| Database Credentials | Rotate credentials and restrict access |
| High Entropy String | Verify whether the value is sensitive |
| Document Metadata | Remove unnecessary confidential metadata |

Providing recommendations helps users understand
how to respond to detected security findings.

### 17. Responsive User Interface

Responsive design allows the application
interface to adapt to different screen sizes.

Important design considerations include:

- Flexible dashboard layouts.
- Readable typography.
- Consistent spacing.
- Accessible navigation.
- Clear severity indicators.
- Responsive security findings tables.
- User-friendly upload controls.
- Visible status and error messages.

### 18. Error Handling and User Feedback

Appropriate user feedback improves the reliability
and usability of the application.

Common messages include:

- Please select a file.
- Unsupported file format.
- File exceeds the permitted size.
- Unable to process the uploaded document.
- Invalid or corrupted ZIP archive.
- Security scan in progress.
- Security scan completed.
- No matching sensitive information detected.
- Security report is ready for download.

A successful scan without findings does not
guarantee that the uploaded files are completely
free from security risks.

### 19. Complete Application Workflow

```text
Start
  |
  v
Open LeakLens Dashboard
  |
  v
Navigate to Project Scanner
  |
  v
Select File or ZIP Archive
  |
  v
Upload and Validate File
  |
  v
Execute Backend Security Scan
  |
  v
Perform Pattern Detection
  |
  v
Perform Entropy Analysis
  |
  v
Extract File Metadata
  |
  v
Classify Security Findings
  |
  v
Generate Dashboard Statistics
  |
  v
Display Detailed Security Findings
  |
  v
Provide Remediation Recommendations
  |
  v
Download Security Report
  |
  v
End
```

## Security Considerations

- Validate all uploaded files on the backend.
- Avoid displaying complete confidential values.
- Prevent unsafe rendering of uploaded file contents.
- Protect security scan results from unauthorized access.
- Restrict unnecessary metadata exposure.
- Avoid storing sensitive information in browser storage.
- Provide appropriate error messages.
- Ensure safe handling of downloadable reports.
- Maintain consistent risk classification.
- Use synthetic sensitive information during testing.

## Practical Activities

- Designing the LeakLens frontend interface.
- Creating the application navigation sidebar.
- Designing dashboard statistics cards.
- Developing the file upload interface.
- Integrating frontend and backend functionality.
- Designing the security findings table.
- Implementing severity-based visual indicators.
- Studying file metadata extraction.
- Exploring PDF document metadata.
- Designing sensitive information masking.
- Preparing dynamic security statistics.
- Improving application usability and responsiveness.
- Preparing the interface for PDF report generation.

## Tools and Technologies Used

- HTML
- CSS
- JavaScript
- Python
- Flask
- JSON
- CSS Grid
- Flexbox
- Visual Studio Code
- Browser Developer Tools
- Git
- GitHub

## Learning Outcomes

- Understood frontend development fundamentals.
- Learned responsive dashboard design.
- Developed knowledge of frontend and backend integration.
- Understood file upload interface development.
- Learned security findings visualization.
- Understood severity-based classification.
- Developed knowledge of file metadata extraction.
- Understood PDF metadata security risks.
- Learned sensitive information masking techniques.
- Understood dynamic security statistics generation.
- Developed knowledge of user interface design
  for cybersecurity applications.

## Conclusion

The thirty-second day of industrial training focused
on frontend development, security dashboard design,
metadata analysis, and integration of the LeakLens
security scanning engine with its user interface.

The application design combines automated security
analysis with structured visualization of detected
findings, severity classifications, affected files,
and remediation recommendations.

The dashboard provides a user-friendly approach
to understanding potential sensitive information
exposure within uploaded files and software projects.

The frontend and backend integration establishes
the foundation for final system testing, automated
PDF report generation, documentation, and deployment
of the LeakLens cybersecurity application.
