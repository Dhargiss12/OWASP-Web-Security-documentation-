# Lab 03: Source Code Disclosure via Backup Files

**OWASP Category:** A02 – Security Misconfiguration  
**Platform:** PortSwigger Web Security Academy  
**Difficulty:** Apprentice  
**Status:** Solved

### Objective
Identify sensitive database credentials exposed through publicly accessible source code backup files.

### Testing Observation
The `robots.txt` file revealed a backup directory. The directory contained a source code backup file that was publicly accessible.

### Vulnerability Identified
Backup files were stored in a publicly accessible location, exposing application source code.

### Information Disclosed
- Application source code.
- Database connection details.
- Hard-coded PostgreSQL database password.

### Security Impact
- Exposure of application implementation details.
- Leakage of database credentials.
- Potential unauthorized database access.

### Remediation
- Prevent public access to backup directories.
- Remove unnecessary backup files from production environments.
- Never hard-code credentials in source code.
- Store secrets in secure secret-management systems.
- Rotate credentials if exposure is suspected.

### Key Learning
Backup files can expose sensitive source code and credentials when they are not properly protected.

### Evidence
`evidence/lab-03.png`
