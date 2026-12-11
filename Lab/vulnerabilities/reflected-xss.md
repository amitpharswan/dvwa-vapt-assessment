# Reflected Cross Site Scripting (XSS)


Reflected Cross-Site Scripting occurs when an application takes user-controlled input and includes it in an immediate 
HTTP response without appropriate output encoding. This can allow attacker-controlled JavaScript to execute in the 
browser when a crafted request is processed.

## Target

- Application: Damn Vulnerable Web Application (DVWA)
- Security Level: Low
- Endpoint: `/vulnerabilities/xss_r/`
- Module: Reflected Cross-Site Scripting
- Parameter: `name`
- CWE: CWE-79
- OWASP Mapping: A03:2021 – Injection

## Test Performed

### 1. Baseline Testing

The following normal input was submitted:

```text id="5pkk34"
Amit
```

The application returned:

```text id="t0a6tr"
Hello Amit
```

This established the normal application response before vulnerability testing.

**Evidence: Baseline Response**

![Baseline Response](../evidence/R1.png)

---
![Baseline Response](../evidence/R5.png)


### 2. Reflected XSS Testing

The following controlled JavaScript payload was submitted:

```html id="ks8xq2"
<script>alert('XSS')</script>
```

The browser displayed a JavaScript alert containing `XSS`, confirming execution of the injected script.

**Evidence: Reflected XSS Alert**
![Baseline Response](./evidence/R2.png)

---
![Baseline Response](../evidence/R3.png)

---

### 3. HTTP Response Verification

The application response contained the supplied script element without appropriate output encoding:

```html id="6x4m1p"
<pre>Hello <script>alert('XSS')</script></pre>
```

This demonstrated that user-controlled input was reflected into the HTML response and interpreted by the browser.

**Evidence: Burp Suite Response**

![Baseline Response](../evidence/R6.png)

---
## Result


User-controlled input supplied through the `name` parameter was reflected into the HTML response without appropriate output encoding, resulting in JavaScript execution in the browser.

## Security Impact

- Manipulation of displayed application content.
- Unauthorised actions within an affected user's application session.
- Exposure of information accessible to the executing script.
- Potential session-related security risks.


## Remediation

- Apply context-aware output encoding.
- Use templates that escape untrusted values by default.
- Avoid inserting untrusted strings into executable HTML or JavaScript contexts.
- Treat input validation as supplementary; it does not replace output encoding.
- Implement a restrictive Content Security Policy (CSP) as defence in depth.
