
# Day 33 – LeakLens Final Testing, PDF Report Generation and Deployment

**Date:** 5 August 2026  
**Domain:** Cybersecurity  
**Organization:** Novem Controls, Mohali  
**Project Name:** LeakLens

## Objective

To perform final system testing, develop automated
PDF security reporting, evaluate application
functionality, prepare project documentation,
and establish the deployment process for LeakLens.

## Topics Covered

- System Integration
- Functional Testing
- Security Testing
- Test Case Preparation
- PDF Report Generation
- ReportLab Library
- Error Handling
- Application Performance Evaluation
- Git and GitHub
- Application Deployment
- Project Documentation
- Future Enhancements

## Project Development

### 1. System Integration

System integration combines the individual modules
of LeakLens into a complete cybersecurity application.

The major application modules include:

- File Upload Module
- File Validation Module
- File Processing Module
- Secret Detection Engine
- Entropy Analysis Module
- Metadata Analysis Module
- Risk Classification Module
- Security Dashboard
- PDF Report Generation Module

Integration allows these modules to communicate
and perform automated security assessments.

### 2. System Testing

System testing is the process of evaluating
application functionality to ensure that the
system behaves according to its requirements.

The major testing categories include:

- Functional testing.
- Integration testing.
- Security testing.
- User interface testing.
- Error handling testing.
- File compatibility testing.
- Performance testing.

### 3. Functional Testing

Functional testing verifies whether individual
application features operate according to their
defined requirements.

The main functionalities selected for testing include:

- Individual file uploading.
- ZIP archive processing.
- PDF document processing.
- Secret pattern detection.
- Entropy calculation.
- Metadata extraction.
- Severity classification.
- Dashboard statistics.
- Security findings visualization.
- PDF report downloading.

### 4. Test Cases

| Test ID | Test Input | Expected Result |
|---|---|---|
| TC01 | Text file containing a demo password | Detect potential hardcoded password |
| TC02 | Python file containing a demo API key | Detect potential API key |
| TC03 | JavaScript file containing a demo token | Detect potential authentication token |
| TC04 | ZIP archive containing multiple source files | Scan supported files |
| TC05 | PDF containing readable sensitive information | Identify matching sensitive patterns |
| TC06 | PDF containing author metadata | Display available metadata |
| TC07 | File containing no matching secrets | Display no matching findings |
| TC08 | Corrupted ZIP archive | Display appropriate error message |
| TC09 | File exceeding the permitted size | Reject oversized file |
| TC10 | Empty file upload | Display validation message |
| TC11 | Suspicious high-entropy string | Generate potential entropy finding |
| TC12 | Completed security scan | Generate downloadable PDF report |

These test cases represent the expected system
behavior. Actual pass or fail results should
be recorded after test execution.

### 5. Security Testing

Security testing evaluates whether the application
handles uploaded files and confidential information
appropriately.

Important security testing scenarios include:

- Invalid file upload attempts.
- Unsupported file formats.
- Unsafe ZIP archive paths.
- Excessively large files.
- Corrupted documents.
- Sensitive information exposure.
- Unsafe rendering of file contents.
- Unauthorized access to scan results.
- Temporary file management.

The application should process uploaded files
without executing their contents.

### 6. PDF Report Generation

PDF report generation allows users to download
structured security assessment results for
documentation and further analysis.

The report is intended to provide a convenient
summary of potential sensitive information
exposure within scanned files.

The main report sections include:

- LeakLens project title.
- Security assessment date.
- Scan summary.
- Total scanned files.
- Total detected findings.
- Severity-based statistics.
- Detailed security findings.
- Affected file names.
- Metadata observations.
- Remediation recommendations.
- Security assessment conclusion.

### 7. ReportLab Library

ReportLab is a Python library used to generate
PDF documents programmatically.

It provides functionality for:

- Creating PDF documents.
- Adding headings and paragraphs.
- Generating structured tables.
- Applying text formatting.
- Adding colors and visual elements.
- Managing page layouts.
- Generating professional reports.

### 8. Basic PDF Report Implementation

Illustrative Python implementation:

```python
from reportlab.platypus import (
    SimpleDocTemplate,
    Paragraph,
    Spacer,
    Table,
    TableStyle
)

from reportlab.lib.styles import getSampleStyleSheet
from reportlab.lib import colors

document = SimpleDocTemplate("LeakLens_Report.pdf")

styles = getSampleStyleSheet()

elements = []

elements.append(
    Paragraph(
        "LeakLens Security Assessment Report",
        styles["Title"]
    )
)

elements.append(Spacer(1, 15))

elements.append(
    Paragraph(
        "Automated Sensitive Data and Secret Detection",
        styles["Normal"]
    )
)

elements.append(Spacer(1, 15))

data = [
    ["File", "Finding", "Severity"],
    ["config.py", "Hardcoded Password", "High"],
    ["settings.js", "API Key", "High"],
    ["report.pdf", "Author Metadata", "Low"]
]

table = Table(data)

table.setStyle(TableStyle([
    ("BACKGROUND", (0, 0), (-1, 0), colors.darkblue),
    ("TEXTCOLOR", (0, 0), (-1, 0), colors.white),
    ("GRID", (0, 0), (-1, -1), 0.5, colors.grey),
    ("BOTTOMPADDING", (0, 0), (-1, 0), 10)
]))

elements.append(table)

document.build(elements)

print("Security report generated successfully.")
```

Illustrative output:

```text
Security report generated successfully.
```

Generated file:

```text
LeakLens_Report.pdf
```

The example uses synthetic security findings
rather than real confidential credentials.

### 9. Security Report Structure

```text
========================================
              LEAKLENS
          SECURITY ASSESSMENT
========================================

Scan Information
----------------
Assessment Date
Scanned File Name
Total Files Scanned

Security Summary
----------------
Critical Findings
High Findings
Medium Findings
Low Findings

Detailed Security Findings
--------------------------
Affected File
Finding Category
Severity
Location
Recommendation

Metadata Analysis
-----------------
Available File Properties
Potential Information Exposure

Security Recommendations
------------------------
Suggested Corrective Actions

========================================
             END OF REPORT
========================================
```

### 10. Illustrative Security Assessment Results

| Severity | Example Number of Findings |
|---|---|
| Critical | 2 |
| High | 5 |
| Medium | 3 |
| Low | 4 |
| Total | 14 |

These values are illustrative and do not
represent measured project testing results.

The actual report should display findings
generated by the security scanning engine.

### 11. Security Recommendations

| Detected Finding | Recommended Action |
|---|---|
| Hardcoded Password | Remove the credential and reset the password |
| API Key | Revoke and rotate the exposed key |
| Authentication Token | Invalidate and regenerate the token |
| Private Key | Revoke and replace the key |
| Database Credentials | Rotate credentials and restrict access |
| High Entropy String | Verify the sensitivity of the detected value |
| Sensitive Metadata | Remove unnecessary confidential metadata |
| Environment File | Prevent unauthorized publication and access |

### 12. Application Performance Evaluation

Performance evaluation helps determine how
efficiently the application processes files
and generates security findings.

Important evaluation parameters include:

- File upload processing time.
- Number of files processed.
- Security scanning duration.
- Memory consumption.
- ZIP archive processing efficiency.
- Detection accuracy.
- Report generation time.
- Application response time.

Performance measurements should be recorded
using controlled test files of different sizes.

### 13. Detection Accuracy

The effectiveness of the secret detection engine
can be evaluated using the following parameters:

- True Positive (TP): Correctly detected secret.
- True Negative (TN): Correctly identified non-secret.
- False Positive (FP): Incorrectly reported secret.
- False Negative (FN): Existing secret not detected.

Accuracy:

Accuracy = (TP + TN) / (TP + TN + FP + FN)

Precision:

Precision = TP / (TP + FP)

Recall:

Recall = TP / (TP + FN)

F1 Score:

F1 Score = 2 × (Precision × Recall) /
           (Precision + Recall)

These evaluation metrics can be used with
a labeled testing dataset to measure detection
performance.

### 14. Git Version Control

Git is a distributed version control system
used to manage source code changes throughout
the software development process.

Common Git commands include:

```bash
git init
git status
git add .
git commit -m "Update LeakLens security scanner"
```

Git provides several advantages:

- Source code version management.
- Tracking application modifications.
- Maintaining development history.
- Managing project documentation.
- Supporting collaborative development.
- Recovering previous source code versions.

### 15. GitHub Repository Management

GitHub provides a platform for hosting
software repositories and project documentation.

A GitHub repository for LeakLens may contain:

- Application source code.
- HTML templates.
- CSS and JavaScript files.
- Python backend.
- Detection logic.
- Report generation module.
- Project dependencies.
- README documentation.
- Synthetic testing files.
- Deployment instructions.

Actual passwords, API keys, private keys,
and other confidential information should
never be committed to the repository.

### 16. Project Directory Structure

Illustrative project structure:

```text
LeakLens/
|
|-- app.py
|-- requirements.txt
|-- README.md
|-- .gitignore
|
|-- templates/
|   |-- index.html
|
|-- static/
|   |-- css/
|   |-- js/
|
|-- tests/
|   |-- sample.txt
|   |-- sample_project.zip
|
|-- reports/
```

The final directory structure depends on the
actual implementation of the project.

### 17. Application Deployment

Application deployment makes the web application
accessible through a suitable hosting environment.

The proposed deployment process includes:

1. Prepare the application source code.
2. Configure project dependencies.
3. Create the requirements.txt file.
4. Upload source code to GitHub.
5. Select a suitable Python hosting platform.
6. Configure the application startup command.
7. Configure necessary environment variables.
8. Deploy the application.
9. Verify application accessibility.
10. Test deployed scanning functionality.

Production deployment should avoid using
Flask's development server and debugging mode.

### 18. Project Documentation

Project documentation provides information
about the application architecture, features,
installation process, and usage instructions.

The README documentation should include:

- Project introduction.
- Problem statement.
- Project objectives.
- Features.
- Technology stack.
- System architecture.
- Installation instructions.
- Application usage.
- Supported file formats.
- Security considerations.
- Project limitations.
- Future enhancements.

### 19. Final System Workflow

```text
                START
                  |
                  v
          Open LeakLens
                  |
                  v
       Upload File or ZIP Archive
                  |
                  v
           Validate Input
                  |
                  v
       Extract Readable Contents
                  |
        +---------+---------+
        |         |         |
        v         v         v
     Secret    Entropy   Metadata
    Detection  Analysis  Analysis
        |         |         |
        +---------+---------+
                  |
                  v
         Collect Security Findings
                  |
                  v
         Classify Risk Severity
                  |
                  v
          Generate Scan Summary
                  |
                  v
        Display Security Dashboard
                  |
                  v
        Provide Recommendations
                  |
                  v
         Generate PDF Report
                  |
                  v
          Download Report
                  |
                  v
                 END
```

### 20. Major Project Features

The LeakLens project is designed around the
following major capabilities:

- Automated sensitive data detection.
- Hardcoded credential identification.
- API key and token detection.
- Regular expression-based scanning.
- Shannon entropy analysis.
- Individual file analysis.
- ZIP archive scanning.
- PDF document analysis.
- File metadata extraction.
- Severity-based risk classification.
- Interactive security dashboard.
- Structured security findings.
- Downloadable PDF security reports.
- Remediation recommendations.

### 21. Project Limitations

- Detection depends on predefined patterns.
- Unknown secret formats may remain undetected.
- Entropy analysis may produce false positives.
- Encrypted or password-protected files may
  require additional processing.
- Image-based documents may require OCR.
- Large archives require resource restrictions.
- Detected credentials may require manual verification.
- The system cannot guarantee complete prevention
  of sensitive information leakage.

### 22. Future Enhancements

Potential future improvements include:

- GitHub repository scanning.
- Git commit history analysis.
- AI-based contextual secret detection.
- Machine learning-based risk classification.
- OCR-based image and document scanning.
- Network security scanning.
- Continuous security monitoring.
- CI/CD pipeline integration.
- Automated credential exposure notifications.
- User authentication and access management.
- Historical security scan management.
- Advanced organizational security dashboards.
- Enterprise-level security policy management.

## Practical Activities

- Integration of project application modules.
- Preparation of functional testing scenarios.
- Preparation of security testing scenarios.
- Development of PDF report generation logic.
- Preparation of structured security reports.
- Review of severity-based security classification.
- Examination of file processing error scenarios.
- Review of application security requirements.
- Preparation of GitHub repository documentation.
- Study of application deployment procedures.
- Identification of project limitations.
- Planning of future project enhancements.
- Final review of the LeakLens architecture.

## Tools and Technologies Used

- Python
- Flask
- HTML
- CSS
- JavaScript
- Regular Expressions
- Shannon Entropy
- ReportLab
- Git
- GitHub
- Visual Studio Code
- Browser Developer Tools
- ZIP File Processing
- PDF Analysis
- JSON

## Learning Outcomes

- Understood complete software development workflows.
- Learned system integration and functional testing.
- Developed knowledge of security testing.
- Learned automated PDF report generation.
- Understood software performance evaluation.
- Learned detection accuracy evaluation metrics.
- Developed knowledge of Git version control.
- Understood GitHub repository management.
- Learned web application deployment concepts.
- Developed project documentation skills.
- Understood the importance of secure software design.
- Gained practical knowledge of cybersecurity automation.

## Final Project Conclusion

LeakLens is a cybersecurity project designed to
identify potentially exposed secrets, credentials,
sensitive information, and confidential metadata
within uploaded files and software projects.

The system combines Python-based file processing,
regular expression-based detection, Shannon entropy
analysis, metadata extraction, severity classification,
and structured security reporting.

The project demonstrates how automated cybersecurity
techniques can help developers and organizations
identify potential accidental information exposure
before publishing or distributing software projects.

LeakLens provides a foundation for further development
of automated secret detection, data leakage prevention,
and organizational security assessment systems.

## Industrial Training Conclusion

The industrial training in cybersecurity at Novem
Controls, Mohali, provided knowledge of computer
networking, Linux administration, network security,
Nmap scanning, web application security, vulnerability
assessment, cybersecurity automation, and sensitive
information protection.

The LeakLens project provided an opportunity to
apply these cybersecurity concepts through software
development and automated security analysis.

The training helped develop technical knowledge,
problem-solving abilities, programming skills,
security awareness, project planning skills,
and an understanding of real-world cybersecurity
challenges.

The knowledge and experience gained during this
training provide a valuable foundation for future
academic projects, professional development,
and advanced cybersecurity research.

---

**Industrial Training Completed**

**Project:** LeakLens

**Domain:** Cybersecurity

**Organization:** Novem Controls, Mohali

**Training Period:** 22 June 2026 – 5 August 2026

**Total Working Days Covered:** 33

---
