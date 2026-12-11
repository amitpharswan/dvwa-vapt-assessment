# Brute Force 

Brute-force attacks involve repeated authentication attempts using different password combinations to gain unauthorised access to an account.

Applications should implement appropriate authentication protections, including rate limiting, monitoring and account security controls, to reduce the risk of automated password guessing.

This assessment documents limited authentication testing and an additional observation involving credentials transmitted through URL query parameters.

## Target

- Application: Damn Vulnerable Web Application (DVWA)
- Security Level: Low
- Endpoint: `/vulnerabilities/brute/`
- HTTP Method: GET
- Parameters: `username`, `password`, `Login`
- CWE Reference: CWE-307 — Improper Restriction of Excessive Authentication Attempts
- Additional CWE Reference: CWE-598 — Use of GET Request Method With Sensitive Query Strings

## Test Performed

### 1. Invalid Authentication Testing

An authentication attempt was submitted using:

- Username: `admin`
- Password: Intentionally incorrect password

The application returned:

```text
Username and/or password incorrect.
```

This established the baseline response for an unsuccessful authentication attempt.

**Evidence: Invalid Login Response**

![Invalid Login](../evidence/bruteforce-invalid-login.png)

### 2. HTTP Request Inspection

The authentication request was captured and inspected using Burp Suite.

The request used the GET method, with the `username` and `password` values included in the URL query string.

This exposed credentials within the request URL.

**Evidence: Burp Suite Failed Request**

![Burp Failed Request](../evidence/bruteforce-burp-failed-request.png)

### 3. Repeated Failed Authentication Attempts

Three consecutive incorrect password attempts were performed.

All three attempts returned the same error message.

No visible account lockout, CAPTCHA challenge, or progressive delay was observed during these attempts.

**Evidence: Repeated Failed Attempts**

![Repeated Failures](../evidence/bruteforce-repeated-failures.png)

### 4. Valid Authentication Verification

A subsequent authentication attempt using the correct local DVWA credentials succeeded.

This confirmed that the application continued to accept valid credentials following the three unsuccessful attempts.

**Evidence: Successful Local Authentication**

![Valid Login](../evidence/bruteforce-valid-login.png)

## Result

Three consecutive unsuccessful authentication attempts did not trigger a visible account lockout, CAPTCHA challenge, or progressive delay.

The testing does not establish that all brute-force protections are absent.

Additionally, credentials were transmitted through GET query parameters, creating a potential exposure risk through browser history, URL handling, and HTTP logging.

## Security Impact

- Increased exposure to repeated password-guessing attempts if effective rate limiting is absent.
- Disclosure of credentials through browser history and URL-handling logs.
- Potential exposure of sensitive query strings in intermediary or application logs.


## Remediation

- Never transmit passwords through URL query parameters.
- Use POST over HTTPS for credential submission.
- Implement server-side rate limiting and authentication monitoring.
- Consider progressive delays and risk-based account protection.
- Implement Multi-Factor Authentication (MFA) where appropriate.
- Avoid exposing sensitive authentication information in application logs.

