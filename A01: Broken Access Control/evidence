## Lab 01: Unprotected Admin Functionality

- **Platform:** PortSwigger Web Security Academy
- **Difficulty:** Apprentice
- **Category:** Broken Access Control (A01)
- **Status:** Solved

### Objective
Identify and access an administrative panel that does not enforce proper access control.

### Vulnerability
The application exposes administrative functionality without proper authorization checks, allowing unauthorized users to perform privileged actions.

### Testing & Observation
1. Accessed the application's `/robots.txt` file.
2. Identified the administrative panel path through the `Disallow` entry.
3. Directly accessed `/administrator-panel`.
4. Successfully accessed the admin panel without proper authorization.
5. Deleted the user `carlos` to complete the lab.

### Impact
An unauthorized user could access administrative functionality and perform privileged operations, such as deleting user accounts.

### Evidence

![Unprotected Admin Functionality - Lab Evidence](evidence/A01/01-unprotected-admin-functionality.png)

### Prevention
- Enforce server-side authorization on every administrative endpoint.
- Restrict administrative functionality to authorized users.
- Never rely on hidden URLs or `robots.txt` to protect sensitive resources.
- Apply the principle of least privilege.

### Key Learning
Hiding an administrative URL does not secure it. Every privileged endpoint must enforce proper server-side authorization, regardless of whether the user knows the URL.

### Reference
[PortSwigger - Unprotected Admin Functionality](https://portswigger.net/web-security/access-control/lab-unprotected-admin-functionality)
