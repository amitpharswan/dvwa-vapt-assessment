# File Upload Validation Weakness

File Upload Validation Weakness occurs when an application does not adequately enforce restrictions on uploaded files. 
Insufficient server-side validation may allow files outside the intended file types to be accepted and stored.
The security impact depends on the accepted file types, storage location, execution permissions and accessibility of uploaded content.

## Target

- Application: Damn Vulnerable Web Application (DVWA)
- Security Level: Low
- Endpoint: `/vulnerabilities/upload/`
- Module: File Upload
- HTTP Method: POST
- Multipart File Parameter: `uploaded`
- Finding Type: File Upload Validation Weakness

## Test Performed

### 1. Upload Functionality Inspection

The upload page displayed the following instruction:

```text
Choose an image to upload
```

A harmless text file named `testfile.txt` was prepared to evaluate whether the application enforced the expected image-file restriction.

**Test File Content:**

```text
DVWA File Upload Security Assessment
This is a harmless test file.
```



### 2. File Upload Testing

The test file was submitted through the application's upload functionality.

Burp Suite inspection showed a multipart upload request containing:

```text
filename="testfile.txt"
Content-Type: text/plain
```

The application returned:

```text
../../hackable/uploads/testfile.txt successfully uploaded!
```

This confirmed that the application accepted and stored the plain-text file.

![Burp Upload Request](../evidence/Up1.png)

---
![Burp Upload Request](../evidence/up2.png)

---
![Burp Upload Request](../evidence/up3.png)

---

### 3. Uploaded File Accessibility Verification

After the upload, the file was accessed through the following local URL:

```text
http://localhost:4280/hackable/uploads/testfile.txt
```

The browser successfully displayed the uploaded text content.

This demonstrated that the uploaded file was accessible through the application's web-accessible uploads directory.


**Evidence: Uploaded File Accessibility**

---
![Burp Upload Request](../evidence/up4.png)


## Result

The application accepted and stored a plain-text file despite displaying an instruction that indicated an image upload was expected.

The uploaded file was also directly accessible through the web-accessible uploads directory.

This finding is documented as a file-type validation weakness and does not establish unrestricted executable file upload.

## Security Impact
- Storage of files outside the intended file-type restrictions.
- Unauthorised distribution of uploaded content.
- Exposure of uploaded files through public URLs.
- Additional risks if executable files are accepted and server-side execution is permitted.


## Remediation

- Enforce a server-side allowlist of permitted image formats.
- Inspect actual file content and validate file signatures rather than relying only on extensions or client-supplied MIME types.
- Generate server-side filenames.
- Store uploaded files outside the web root where possible.
- Disable script execution in upload directories.
- Enforce file-size limits and least-privilege filesystem permissions.
- Restrict direct access to uploaded content where appropriate.
