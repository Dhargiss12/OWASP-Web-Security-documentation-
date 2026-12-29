# A01: Broken Access Control

## 1. Description

**Access Control** determines what an authenticated user is allowed to access or perform within an application.

A user should not have permissions beyond their assigned privileges.

**Broken Access Control** occurs when an application fails to properly enforce these restrictions, allowing users to perform unauthorized actions or access resources they shouldn't.

### Key distinction
- **Authentication:** Who are you?
- **Authorization:** What are you allowed to do?

---

## 2. Common Vulnerabilities

### 2.1 Deny by Default
Applications should deny access unless permission is explicitly granted.

- Incorrect implementation may allow unauthorized users to access protected resources.
- Violates the principle of least privilege.

### 2.2 Access Control Bypass
Attackers may bypass authorization checks by manipulating:

- URL parameters.
- HTML or client-side restrictions.
- API requests.
- Application state or workflow.

**Example:** A normal user directly accesses an administrator-only endpoint.

### 2.3 IDOR (Insecure Direct Object Reference)
Occurs when an application allows users to access another user's resources by manipulating object identifiers without proper authorization checks.

**Example:**
- Alice accesses `/api/users/101`.
- She changes the ID to `/api/users/102`.
- The application returns Bob's private information without verifying ownership.

### 2.4 HTTP Method-Level Authorization Failure
Applications may restrict access to certain pages but fail to enforce authorization on API methods.

**Example:**
- A normal user can access an API endpoint.
- The application fails to verify whether that user is authorized to perform a DELETE operation.

### 2.5 Privilege Escalation

Occurs when an attacker gains permissions beyond their assigned privileges.

**Types:**

- **Horizontal Privilege Escalation:** Accessing another user's resources at the same privilege level.
- **Vertical Privilege Escalation:** Gaining higher privileges, such as administrator access.

### 2.6 Metadata Manipulation
Attackers manipulate client-controlled authentication or authorization data.

Examples:
- Tampering with JWT claims.
- Modifying cookies.
- Changing role or privilege values.

This becomes a vulnerability when the server trusts manipulated data without proper validation.

### 2.7 CORS Misconfiguration
Incorrect Cross-Origin Resource Sharing (CORS) configurations may allow unauthorized websites to make browser-based cross-origin requests and potentially access sensitive responses.

**Example:** An application improperly trusts arbitrary origins.

### 2.8 Forced Browsing
Occurs when an attacker directly requests restricted URLs or resources without navigating through the intended application interface.

**Example:** A normal user directly visits `/admin/dashboard` without proper authorization checks.

---

## 3. Prevention Guidelines

| # | Guideline | Remember |
|---|---|---|
| 1 | Server-side authorization | Always verify permissions on the backend. |
| 2 | Deny by default | No permission = No access. |
| 3 | Reusable access control | Use centralized, consistent authorization checks. |
| 4 | Record ownership | Users should access only records they are authorized to access. |
| 5 | Business rule enforcement | Enforce limits and restrictions on the backend. |
| 6 | Disable directory listing | Hide sensitive files, backups and `.git` directories. |
| 7 | Log access failures | Record unauthorized attempts and alert admins. |
| 8 | Rate limiting | Restrict excessive API requests. |
| 9 | Session/JWT security | Invalidate sessions and use short-lived JWTs. |
| 10 | Established frameworks | Use trusted security frameworks and patterns. |
| 11 | Functional testing | Test both authorized and unauthorized access. |

---

## 4. Important Terminologies

| Term | Definition |
|---|---|
| IDOR | Accessing another user's resources without proper authorization. |
| CORS | Controls permitted cross-origin browser requests. |
| Rate Limiting | Restricts the frequency of requests. |
| JWT | JSON Web Token used to carry claims between parties. |
| Server-side Authorization | Verifying user permissions on the backend. |
| Privilege Escalation | Gaining permissions beyond assigned privileges. |
| Forced Browsing | Directly requesting restricted resources or URLs. |
| RBAC | Role-Based Access Control; permissions are assigned through roles. |

---

## 5. Practical Learning

**Learning resources:**
- [OWASP A01: Broken Access Control](https://owasp.org/Top10/2025/A01_2025-Broken_Access_Control/)
- [PortSwigger Web Security Academy](https://portswigger.net/web-security)
- [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)

Practical focus:
- IDOR vulnerabilities.
- Horizontal and vertical privilege escalation.
- Access control bypass.
- Forced browsing.
- JWT-based authorization weaknesses.
- CORS misconfiguration.

---

## 6. Key Takeaway

Never trust the client.

Always enforce authorization on the server, follow the principle of least privilege, validate resource ownership, and test access-control restrictions across all application endpoints.
