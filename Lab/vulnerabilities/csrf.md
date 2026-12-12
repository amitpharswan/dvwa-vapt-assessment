# Cross Site Request Forgery (CSRF)


Cross-Site Request Forgery (CSRF) is a web application vulnerability that allows an attacker to induce an authenticated user's browser to 
submit an unintended request to an application where the user is already authenticated.

If the application does not adequately validate the legitimacy of state-changing requests, an attacker may trigger actions using the victim's authenticated session.

## Target

- Application: Damn Vulnerable Web Application (DVWA)
- Security Level: Low
- Endpoint: `/vulnerabilities/csrf/`
- Affected Action: Authenticated Password Change
- HTTP Method: GET
- Parameters: `password_new`, `password_conf`, `Change`
- CWE: CWE-352 — Cross-Site Request Forgery (CSRF)

## Test Performed

### 1. Normal Password-Change Request Inspection

The normal password-change request was inspected using Burp Suite.

The captured request used GET parameters for:

- `password_new`
- `password_conf`
- `Change`

No visible anti-CSRF token was identified in the captured request.

**Evidence: Normal Password-Change Request**

![Normal CSRF Request](../evidence/cs1.png)

---
![Normal CSRF Request](../evidence/cs2.png)

---
![Normal CSRF Request](../evidence/cs3.png)

---
### 2. Cross-Site Request Forgery Testing

A locally hosted HTML proof-of-concept form was used to submit a cross-site password-change request while the tester had an authenticated DVWA session.

The request included the required password-change parameters.

The browser request contained the following Fetch Metadata header:

```text
Sec-Fetch-Site: cross-site
```

This indicated that the request originated from a different site.

The application returned:

```text
Password Changed.
```

**Evidence: CSRF Proof of Concept**


![Normal CSRF Request](../evidence/cs5.png)

---
![Normal CSRF Request](../evidence/cs6.png)

---
![Burp Cross-Site Request](../evidence/CsrfSucess.png)

### 3. Burp Suite Verification

The cross-site HTTP request and corresponding response were inspected using Burp Suite.

The request included the password-change parameters and the `Sec-Fetch-Site: cross-site` header.

**Evidence: Burp Suite Cross-Site Request**

![BurpRq](../evidence/bsCrossSiteRq.png)
![BurpRq](./evidence/bsCrossSiteRq.png)
![BurpRq](/evidence/bsCrossSiteRq.png)
![Burp Cross-Site Request](../evidence/bsCrossSiteRq.png)

---
### 4. Password Change Verification

After the request was submitted:

1. The tester logged out of DVWA.
2. The tester successfully authenticated using the newly configured password.
3. The original test account password was subsequently restored to `admin`.

---
![Burp Cross-Site Request](../evidence/PsswdChgVerification.png)

---
## Result


A cross-site request successfully changed the password of an authenticated DVWA account without requiring a direct password-change action from the user.

The successful re-authentication with the new password confirmed that the state-changing operation was completed.

## Security Impact

- Unauthorised password changes.
- Loss of access to user accounts.
- Account takeover, depending on application behaviour and additional security controls.
- Unauthorised execution of other vulnerable state-changing actions.


## Remediation

- Require unpredictable, session-bound anti-CSRF tokens for all state-changing requests.
- Validate anti-CSRF tokens server-side.
- Use POST rather than GET for password changes and other state-changing operations.
- Configure appropriate `SameSite` cookie attributes as defence in depth.
- Validate request origin information as an additional security control.
- Require re-authentication for sensitive account changes where appropriate.
