# Lab 02: Information Disclosure on Debug Page

**OWASP Category:** A02 – Security Misconfiguration
**Platform:** PortSwigger Web Security Academy
**Difficulty:** Apprentice
**Status:** Solved

### Objective

Identify sensitive application information exposed through a publicly accessible debug page.

### Testing Observation

An HTML comment on the homepage revealed a link to a debugging endpoint. Accessing the endpoint exposed application diagnostic information.

### Vulnerability Identified

A debugging interface was accessible without appropriate access restrictions.

### Information Disclosed

- Application environment information.
- Internal diagnostic details.
- SECRET_KEY environment variable.

### Security Impact

- Exposure of sensitive configuration information.
- Potential compromise of application secrets.
- Increased risk of unauthorized access if exposed secrets are usable.

### Remediation

- Disable debug interfaces in production.
- Restrict diagnostic endpoints to authorized personnel.
- Protect environment variables and application secrets.
- Remove unnecessary internal information from public responses.

### Key Learning

Debugging features should never expose sensitive application information to unauthorized users.

### Evidence

`evidence/lab-02.png`
