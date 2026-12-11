# DOM XSS


DOM-Based Cross-Site Scripting occurs when client-side JavaScript processes untrusted input and inserts it into the Document Object Model (DOM) through an unsafe operation. 
This can allow attacker-controlled content to execute JavaScript in the context of the affected application.

## Target

- Application: Damn Vulnerable Web Application (DVWA)
- Security Level: Low
- Endpoint: `/vulnerabilities/xss_d/`
- HTTP Method: GET
- Query Parameter: `default`
- CWE: CWE-79
- OWASP Mapping: A03:2021 – Injection

## Test Performed

### 1. Baseline Testing

The normal application URL used the following parameter:

```text
?default=English
```

Selecting French changed the displayed page language, confirming that the application used the URL parameter to control the language selection.

**Evidence: Baseline English Language**



![Eng Language](../evidence/D1.png)

**Evidence: French Language Selection**

![French Language](../evidence/D2.png)

---

![French Language](../evidence/D4.png)


---
### 2. DOM XSS Testing

The following controlled URL was tested in the local DVWA environment:

```text
http://localhost:4280/vulnerabilities/xss_d/?default=<script>alert('DOM-XSS')</script>
```

The browser displayed a JavaScript alert containing `DOM-XSS`, confirming successful execution of the injected script.

**Evidence: DOM XSS Alert**

![French Language](../evidence/D5.png)

---

![French Language](../evidence/D6.png)

---




### 3. Client-Side Source Code Analysis

The following JavaScript source was inspected during testing:

```javascript
if (document.location.href.indexOf("default=") >= 0) {
    var lang = document.location.href.substring(document.location.href.indexOf("default=")+8);
    document.write("<option value='" + lang + "'>" + decodeURI(lang) + "</option>");
    document.write("<option value='' disabled='disabled'>----</option>");
}
```

The source reads URL-controlled data through `document.location.href`, extracts the parameter value, and inserts it into the page using `document.write()`.

![French Language](../evidence/D7.png)

---
**Source-to-Sink Analysis:**

- Source: `document.location.href`
- Data extraction: `substring()`
- Transformation: `decodeURI()`
- Sink: `document.write()`
- Observed impact: JavaScript execution in the browser.

## Result

URL-controlled input reached an unsafe DOM-writing sink through client-side JavaScript, resulting in JavaScript execution in the browser.

## Security Impact

Depending on the application context and security controls, this could lead to:

- Unauthorised actions performed in a user's session.
- Exposure of accessible page information.
- Manipulation of application content.
- Potential session-related security risks.


## Remediation

- Avoid inserting untrusted URL data using `document.write()`.
- Use safe DOM APIs such as `textContent` when inserting plain text.
- Apply context-appropriate output encoding.
- Validate untrusted input before processing.
- Avoid treating URL-controlled data as trusted HTML.
