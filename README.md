
# Web Application Vulnerability Assessment & Penetration Testing
A manual security assessment of **Damn Vulnerable Web Application (DVWA)**, performed in a local lab using Burp Suite Community Edition.

The assessment covered 11 DVWA vulnerability modules at **Security Level: Low**. 

Testing involved inspecting application inputs, intercepting HTTP traffic, validating vulnerable behaviour and recording supporting evidence.

## Lab Environment

| Component | Configuration |
|:---|:---|
| Target | Damn Vulnerable Web Application (DVWA) |
| Deployment | Docker |
| Target URL | `http://localhost:4280` |
| Host OS | macOS |
| Security Level | Low |
| Testing Tool | Burp Suite |


## Vulnerabilities Tested

| Module | Testing performed |
|:---|:---|
| SQL Injection | Tested SQL injection using application input and Burp Repeater. |
| Blind SQL Injection | Compared true and false SQL conditions. |
| Reflected XSS | Tested reflected JavaScript execution. |
| Stored XSS | Tested persistent JavaScript execution through the guestbook. |
| DOM-Based XSS | Tested client-side input handling and inspected the relevant JavaScript. |
| OS Command Injection | Tested command execution through the IP input parameter. |
| Local File Inclusion | Tested local file path traversal and file access. |
| File Upload | Tested file upload acceptance and direct accessibility of an uploaded text file. |
| CSRF | Tested a cross-site password-change request in an authenticated session. |
| Brute Force | Performed three manual failed login attempts and checked the login response. |
| Weak Session IDs | Captured and examined six `dvwaSession` values for predictability. |

## Tools 

- **DVWA** — Vulnerable application used as the testing target.
- **Burp Suite Community Edition** — Proxy, HTTP history and Repeater for request inspection and validation.
- **Docker Desktop** — Local deployment of DVWA.
- **Web Browser** — Application interaction and verification.
- **macOS** — Host environment.



## Assessment Report

- Technical findings and observed behaviour
- Testing evidence and references
- Security impact and risk assessment
- Remediation recommendations


---
