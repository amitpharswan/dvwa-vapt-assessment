# SQL Injection

SQL Injection occurs when an application incorporates untrusted user input into SQL queries without proper parameterisation. This can allow an attacker to manipulate query logic and access database records beyond the intended scope.

## Target
- Application: Damn Vulnerable Web Application (DVWA)
- Security Level: Low
- Module: SQL Injection
- Endpoint: `/vulnerabilities/sqli/`
- HTTP Method: GET
- Parameter: `id`
- **CWE:** CWE-89
- **OWASP Mapping:** A03:2021 – Injection

## Test Performed

### 1. Baseline Testing

The baseline input was:

```text
1
```

The application returned the record for ID 1, displaying the first name `admin` and surname `admin`.

**Evidence: Normal Input**

![normal](../evidence/sqli01.png)

### 2. SQL Injection Testing

The following controlled input was submitted:

```text
1' OR '1'='1
```

The application returned five records instead of restricting the response to the record associated with ID 1:

- admin
- Gordon Brown
- Hack Me
- Pablo Picasso
- Bob Smith

**Evidence: Successful SQL Injection**

![normal](../evidence/successful-injection.png)

---




### 3. Burp Suite Verification

The HTTP request was captured through Burp Suite Proxy HTTP history and reproduced using Burp Suite Repeater.

The Repeater response returned the same five user records, confirming the observed behaviour.

**Evidence: Burp Suite Repeater**

![BurpSuiteEvd](../evidence/BurpSuiteEvd.png)

---
## Result

The supplied input altered the SQL query behaviour and caused the application to return multiple user records beyond the intended single-record response.



## Remediation

- Use prepared statements or parameterised queries.
- Validate the expected data type and range of the `id` parameter on the server.
- Apply least-privilege database permissions.
- Avoid exposing database errors or internal implementation details to users.
- Implement appropriate security logging and monitoring.
