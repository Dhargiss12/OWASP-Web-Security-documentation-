# Lab 01: Information Disclosure in Error Messages

**OWASP Category:** A02 – Security Misconfiguration  
**Platform:** PortSwigger Web Security Academy  
**Difficulty:** Apprentice  
**Status:** Solved

### Objective
Identify the framework version disclosed through verbose application error messages.

### Testing Observation
An unexpected input data type was supplied through the `productId` parameter. The application returned a detailed exception and stack trace.

### Vulnerability Identified
The application exposed internal technical information through an unhandled error response.

### Information Disclosed
- Apache Struts 2
- Framework version: 2.3.31
- Internal application stack trace

### Security Impact
- Reveals the technology stack.
- Helps identify potentially vulnerable framework versions.
- Provides useful technical information for further attacks.

### Remediation
- Implement generic error responses.
- Disable detailed error messages in production.
- Log exceptions securely on the server.
- Keep frameworks updated.

### Key Learning
Verbose error messages can expose internal application details and help attackers identify weaknesses.

### Evidence
`evidence/lab-01.png`
