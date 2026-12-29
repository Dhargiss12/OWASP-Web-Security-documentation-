## Lab 02: User Role Controlled by Request Parameter

- **Platform:** PortSwigger Web Security Academy
- **Difficulty:** Apprentice
- **Category:** Broken Access Control (A01)
- **Status:** Solved

### 1. Objective
Identify and exploit an access-control vulnerability where the application determines administrator privileges using a client-controlled cookie.

### 2. Vulnerability
The application trusts a forgeable cookie named `Admin` to determine whether a user has administrative privileges.

Since the cookie is controlled by the client and is not properly protected or validated, a user can manipulate its value to gain unauthorized administrative access.

### 3. Testing & Observation
1. Attempted to access the `/admin` endpoint without administrative privileges.
2. Logged in using the provided lab account.
3. Intercepted the login response using Burp Suite Proxy.
4. Observed the `Admin=false` cookie in the response.
5. Modified the cookie value to `Admin=true`.
6. Accessed the `/admin` endpoint with the modified cookie.
7. Successfully accessed the administrative panel.
8. Deleted the user `carlos` to complete the lab.

### 4. Impact
An unauthorized user could manipulate the client-controlled cookie to gain administrative privileges and perform restricted operations, including deleting user accounts.

### 5. Evidence

![User Role Controlled by Request Parameter - Lab Evidence](evidence/A01/02-user-role-controlled-by-request-parameter.png)

### 6. Prevention
- Never trust client-controlled cookies for authorization decisions.
- Enforce role-based authorization on the server side.
- Retrieve user roles from trusted server-side storage.
- Validate authorization on every privileged endpoint.
- Protect cookie integrity where appropriate, but do not treat signing alone as a replacement for server-side authorization.

### 7. Key Learning
Authorization decisions must never depend on untrusted client-controlled values. A user should not be able to gain administrative privileges simply by modifying a cookie.

### Reference
[PortSwigger - User Role Controlled by Request Parameter](https://portswigger.net/web-security/access-control/lab-user-role-controlled-by-request-parameter)
