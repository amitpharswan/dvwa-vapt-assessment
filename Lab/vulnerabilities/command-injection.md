# OS Command Injection

OS Command Injection occurs when an application passes untrusted user input to an operating-system command without proper validation or safe command handling. 
This can allow an attacker to execute additional commands with the privileges of the application process.

## Target

- Application: Damn Vulnerable Web Application (DVWA)
- Security Level: Low
- Endpoint: `/vulnerabilities/exec/`
- HTTP Method: POST
- Parameter: `ip`
- CWE: CWE-78
- OWASP Mapping: A03:2021 – Injection

## Test Performed

### 1. Baseline Testing

The following input was submitted:

```text
127.0.0.1
```

The application executed a ping operation and reported four packets received with zero packet loss.

**Evidence: Baseline Ping Response**

![Baseline Ping01](../evidence/C1.png)

---
![Baseline Ping02](../evidence/C2.png)

---
### 2. OS Command Injection Testing

The following controlled input was submitted:

```text
127.0.0.1; whoami
```

The application response contained the original ping output followed by:

```text
www-data
```

This indicated that the additional operating-system command was executed successfully.

**Evidence: Command Injection Result**

![CliInj01](../evidence/C3.png)

---
![Cliinj02](../evidence/C4.png)

---
### 3. Burp Suite Verification

The POST request was captured and inspected using Burp Suite Repeater.

The request and corresponding response were reviewed to verify the injected input and observed command output.

**Evidence: Burp Suite Repeater**


![BrpStEvd1](../evidence/C5.png)

## Result


The application accepted user-controlled input that altered the intended command execution flow. The additional `whoami` command executed successfully and returned `www-data`, identifying the operating-system account under which the command ran.

## Security Impact
- Unauthorised access to application files.
- Exposure of server information.
- Modification or deletion of accessible files.
- Further exploitation depending on process privileges and system restrictions.

## Remediation

- Avoid invoking operating-system shells with user-controlled input.
- Use safe process APIs with argument separation.
- Validate the expected IP address format on the server.
- Run application processes with least-privilege permissions.
- Restrict filesystem and network access.
- Implement process isolation and appropriate security monitoring.
