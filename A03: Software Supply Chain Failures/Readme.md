# A03:2025 – Software Supply Chain Failures

## Overview

Software Supply Chain Failures occur when vulnerabilities or compromises affect the components, tools, and processes involved in building, distributing, or updating software.

## Common Security Risks

- Vulnerable or outdated third-party dependencies
- Malicious or untrusted packages
- Dependency confusion and typosquatting
- Compromised CI/CD pipelines
- Insecure software update mechanisms
- Unmaintained libraries and components
- Exposed build credentials and secrets

## Attack Surface

- Package managers and repositories
- Third-party libraries and frameworks
- Source code repositories
- Build systems and CI/CD pipelines
- Container images and registries
- Software update and distribution systems

## Security Testing Approach

- Identify direct and transitive dependencies.
- Check dependency versions and known vulnerabilities.
- Verify package sources and maintainers.
- Review CI/CD access controls and configurations.
- Examine software update and artifact integrity processes.
- Maintain a Software Bill of Materials (SBOM).

## Prevention and Mitigation

- Use trusted package repositories.
- Remove unnecessary dependencies.
- Regularly scan dependencies for vulnerabilities.
- Maintain and review an SBOM.
- Apply timely security updates.
- Protect source repositories and CI/CD pipelines.
- Enforce MFA and least-privilege access.
- Verify package signatures and artifact provenance.

## Practical Lab Exercises

| No. | PortSwigger Lab | Status |
|---|---|---|
| 01 | Client-side prototype pollution in third-party libraries | Pending |

## Key Learning Outcomes

- Understand software supply chain risks.
- Recognize vulnerabilities in third-party components.
- Understand dependency management and security scanning.
- Learn the importance of SBOM and CI/CD security.

## References

- [OWASP Top 10:2025 – A03](https://top10.owasp.org/2025/A03_2025-Software_Supply_Chain_Failures/)
- [OWASP Dependency-Check](https://owasp.org/www-project-dependency-check/)
- [OWASP Dependency-Track](https://dependencytrack.org/)
- [OSV – Open Source Vulnerabilities](https://osv.dev/)

**Disclaimer:** Practical testing is performed only in authorized learning environments.
