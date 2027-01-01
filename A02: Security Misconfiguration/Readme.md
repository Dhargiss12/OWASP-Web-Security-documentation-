# A02:2025 – Security Misconfiguration

## Overview
Security Misconfiguration occurs when an application, server, framework, or cloud service is configured insecurely, exposing sensitive information or creating unintended attack surfaces.

## Common Security Issues
- Verbose error messages and stack traces
- Exposed debugging interfaces
- Publicly accessible backup files
- Information leakage through application responses
- Insecure default configurations
- Exposure of sensitive configuration data

## Practical Lab Exercises

| No. | PortSwigger Lab | Vulnerability Demonstrated | Status |
|---|---|---|---|
| 01 | Information disclosure in error messages | Framework version disclosure through stack traces | Solved |
| 02 | Information disclosure on debug page | Exposure of sensitive environment variables | Solved |
| 03 | Source code disclosure via backup files | Source code and database credential exposure | Solved |

## Security Testing Approach
- Examine application error responses.
- Identify publicly accessible debugging endpoints.
- Inspect exposed directories and backup files.
- Check for sensitive information in application responses.
- Evaluate whether disclosed information creates further security risks.

## Prevention and Mitigation
- Disable debugging features in production.
- Implement generic error responses.
- Restrict access to diagnostic endpoints.
- Prevent public access to backup and source code files.
- Remove hard-coded credentials and secrets.
- Apply secure configuration baselines.
- Regularly review application and server configurations.

## Key Learning Outcomes
- Understand how insecure configurations expose sensitive information.
- Recognize information disclosure vulnerabilities.
- Assess the security impact of leaked technical information.
- Understand practical prevention and remediation techniques.

## Evidence
Screenshots demonstrating successful completion of the three PortSwigger Academy labs are maintained in the `evidence/` directory.

## References
- [OWASP Top 10:2025 – Security Misconfiguration](https://owasp.org/Top10/2025/A02_2025-Security_Misconfiguration/)
- [PortSwigger Web Security Academy – Information Disclosure](https://portswigger.net/web-security/information-disclosure)

**Disclaimer:** All practical exercises were performed in authorized PortSwigger Web Security Academy labs.
