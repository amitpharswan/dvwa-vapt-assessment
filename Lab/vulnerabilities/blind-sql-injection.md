# Blind SQL Injection

Blind SQL Injection occurs when an application executes unsanitised SQL queries but does not directly display database query results or errors. An attacker can infer database behaviour by observing differences in application responses.

## Target

- Application: DVWA
- Security level: Low
- Endpoint: `/vulnerabilities/sqli_blind/`
- Parameter: `id` (GET)

## Test performed

Baseline input:

```text
1
```

Response:

```text
User ID exists in the database.
```

True-condition input:

```text
1' AND '1'='1
```

The response remained `User ID exists in the database.`

![e1](../evidence/Bsql01.png)

---
![e2](../evidence/Bsql03.png)

---
False-condition input:

```text
1' AND '1'='2
```

The response changed to `User ID is MISSING from the database.`

Both true and false Boolean conditions were reproduced and verified using Burp Suite Repeater. 

An earlier malformed request returned HTTP 400 and was not used as successful evidence the corrected request produced the expected false-condition response.


![e3](../evidence/Bsql02.png)

---


## Result

The application response differed according to whether the supplied Boolean condition was true or false.

![e4](../evidence/Bsql04.png)

---
## Remediation

- Use parameterised queries or prepared statements.
- Validate the expected format and range of `id`.
- Apply least-privilege database permissions.
- Avoid responses that disclose unnecessary database-dependent details.
