# Vulnerability Assessment Report for a Live Website

<p align="center">
  <strong>Future Interns</strong><br>
  Task 01 | Web Application Security Assessment
</p>

---

## Project Overview

This project was completed as part of **Task 1 of the Future Interns Cyber Security Internship Program**.

The objective of this project is to perform a security assessment of a web application, identify potential security weaknesses, evaluate their associated risks, and provide practical recommendations to improve the application's security posture.

The assessment focuses on network service identification, passive web application security analysis, and browser-based security inspection.

The target application used for this educational assessment is **OWASP Juice Shop**, hosted locally using Docker.

## Project Objectives

- Identify potential security weaknesses in a web application.
- Perform basic network service and port assessment.
- Analyze HTTP requests and responses.
- Identify potential security misconfigurations.
- Review security-related HTTP response headers and cookies.
- Classify findings according to their risk levels.
- Explain potential security impacts.
- Recommend appropriate remediation measures.
- Prepare a professional vulnerability assessment report.

## Target Application

| Detail | Information |
|---|---|
| Application | OWASP Juice Shop |
| Application Type | Intentionally Vulnerable Web Application |
| Deployment | Docker |
| Testing Environment | Localhost |
| Target URL | http://localhost:3000 |
| Assessment Type | Educational Security Assessment |
| Testing Scope | Authorized, Read-Only Assessment |

**Note:** The assessment was conducted against a locally hosted training application, not an unauthorized third-party production website.

## Tools and Technologies Used

### 1. Nmap

**Purpose:** Network service identification and basic port assessment.

Activities:
- Checked the configured application port.
- Identified port availability.
- Examined available service information.
- Documented the observed network exposure.

### 2. OWASP ZAP

**Purpose:** Passive web application security assessment.

Activities:
- Configured the application through ZAP's Manual Explore functionality.
- Captured normal browser traffic.
- Performed passive security analysis.
- Reviewed generated security alerts.
- Examined alert descriptions, evidence, risk and confidence.
- Exported the assessment report.

### 3. Browser Developer Tools

**Purpose:** Browser-based security inspection.

Activities:
- Inspected HTTP network requests.
- Reviewed HTTP response headers.
- Examined browser-visible application information.
- Collected evidence for security observations.

### 4. Docker

**Purpose:** Local deployment of the intentionally vulnerable training application.

### 5. Canva

**Purpose:** Design and presentation of the final vulnerability assessment report.

## Assessment Methodology

The assessment followed a structured workflow.

### Phase 1 – Target Preparation
- Selected OWASP Juice Shop as the training application.
- Deployed the application locally using Docker.
- Verified application accessibility.

### Phase 2 – Network Assessment
- Used Nmap to inspect the locally exposed application port.
- Reviewed the detected port state and service information.
- Documented the scan results.

### Phase 3 – Passive Web Security Assessment
- Configured OWASP ZAP.
- Browsed the application through the ZAP browser.
- Allowed passive scanning to analyze captured traffic.
- Reviewed and documented the generated alerts.

### Phase 4 – Browser Security Inspection
- Used Browser Developer Tools.
- Inspected network requests and response headers.
- Collected supporting screenshots.

### Phase 5 – Risk Analysis and Reporting
- Reviewed potential security findings.
- Classified findings according to their severity.
- Evaluated potential impacts.
- Prepared remediation recommendations.
- Organized technical evidence into a final report.

## Risk Classification

| Risk Level | Description |
|---|---|
| High | Potentially significant security impact requiring priority review. |
| Medium | Security weakness that may create meaningful risk. |
| Low | Lower-impact security issue or configuration weakness. |
| Informational | Security observation that may help understand the application. |

## Project Structure

```text
FUTURE_CS_01/
│
├── README.md
│
├── Report/
│   └── Vulnerability_Assessment_Report.pdf
│
├── Evidence/
│   ├── nmap/
│   │   └── nmap-scan.png
│   │
│   ├── owasp-zap/
│   │   ├── Zap-Report.html
│   │   ├── 01-CSP.png
│   │   ├── 02-cross-domain misconfiguration.png
│   │   ├── 03-information-disclosure.png
│   │   ├── 04-anti-clickjacking.png
│   │   └── 05-session-id.png
|   |   └── 06-dangerous-javascript-functions.png
|   |   └── 07-private-ip-disclosure.png
|   |   └── 08-transport-security.png
|   |   └── 09-timestamp-disclosure.png
|   |   └── 10-x-content-type.png
│   │
│   └── browser-devtools/
│       └── networks-headers.png
│       └── application-storage.png
|       └── cookie.png

```

## Evidence and Documentation

Supporting evidence is organized in the `Evidence/` directory.

The complete vulnerability assessment report is available in:

`Report/Vulnerability_Assessment_Report.pdf`

The raw OWASP ZAP report is available in:

`Evidence/owasp-zap/zap-report.html`

## Scope and Limitations

- The assessment was performed in a local training environment.
- OWASP ZAP was used for passive scanning.
- Network assessment was limited to the locally hosted application port.
- No exploitation, brute-force testing, denial-of-service testing, or unauthorized access attempts were performed.
- Automated scanner alerts require manual validation.
- The assessment does not represent a comprehensive security audit or guarantee that the application is free from vulnerabilities.

## References

- [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/)
- [OWASP ZAP Documentation](https://www.zaproxy.org/docs/)
- [Nmap Official Documentation](https://nmap.org/book/man.html)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)

## Author

**Name:** Hari Shankar RR

**Internship Organization:** Future Interns

**Domain:** Cyber Security

**Task:** Task 1 – Vulnerability Assessment Report for a Live Website

**GitHub:** https://github.com/hari2007shankar-dev/

---

## Disclaimer

This project was developed for educational and internship purposes.

The assessment was conducted against a locally hosted intentionally vulnerable training application. All testing was limited to the stated authorized scope.

The findings and recommendations are intended to demonstrate basic vulnerability assessment, security analysis, and technical reporting skills.
