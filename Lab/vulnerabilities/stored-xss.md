# Stored Cross Site Scripting (Stored XSS)

Stored Cross-Site Scripting occurs when an application stores untrusted user input and later renders it
in a web page without appropriate output encoding or sanitisation. This can allow attacker-controlled JavaScript to execute in the browser whenever the affected content is displayed.

## Target

- Application: Damn Vulnerable Web Application (DVWA)
- Security Level: Low
- Endpoint: `/vulnerabilities/xss_s/`
- Module: Stored Cross-Site Scripting
- Input Fields: Guestbook name and message
- Tested Field: Message
- CWE: CWE-79
- OWASP Mapping: A03:2021 – Injection

## Test Performed

### 1. Baseline Testing

A normal guestbook entry was submitted to observe the application's standard behaviour before testing.

**Evidence: Normal Guestbook Entry**

![Evd01](../evidence/SXSS.png)

---
![Evd02](../evidence/s1.png)

---


### 2. Stored XSS Testing

The following JavaScript payload was submitted through the guestbook message field:

```html
<script>alert('Stored XSS')</script>
```

The browser displayed a JavaScript alert containing `Stored XSS`, indicating that the submitted script was executed.

**Evidence: Stored XSS Alert**
![Script](../evidence/s2.png)

---
![Alert](../evidence/s3.png)

### 3. Persistence Verification

After the payload was submitted, the page was refreshed without resubmitting the guestbook form.

The JavaScript alert appeared again when the stored guestbook content was rendered.

This demonstrated that the payload persisted in the application's stored guestbook content.

**Evidence: Persistent Guestbook Entry**

![Persistent Entry](../evidence/stored-xss-persistent-entry.png)

### 4. Burp Suite Verification

The submission request and corresponding application response were inspected using Burp Suite.

The response contained the submitted script within the guestbook comments.

**Evidence: Burp Suite Request and Response**

![Burp Request Response](../evidence/stored-xss-burp-request-response.png)

## Result

The application stored the submitted JavaScript payload in the guestbook message field and executed it again when the guestbook content was rendered after refreshing the page.

This confirms Stored Cross-Site Scripting in the tested DVWA module.

## Security Impact

In a production application, Stored XSS could potentially affect users who view the compromised content.

Depending on the application's functionality and browser security controls, potential consequences include:

- Unauthorised actions within an affected user's application session.
- Manipulation of displayed application content.
- Exposure of information accessible to the executing script.
- Potential session-related security risks.


## Remediation

- Apply context-aware output encoding whenever stored content is rendered.
- Use secure templating mechanisms that escape untrusted content by default.
- Avoid unsafe HTML insertion.
- Validate content according to application requirements.
- Implement Content Security Policy (CSP) as an additional defence-in-depth measure.


