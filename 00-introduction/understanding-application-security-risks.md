# Understanding Application Security Risks

## 1. Overview

Application security risk refers to the potential harm caused when attackers exploit weaknesses in an application.

Risk depends on several factors, including application exposure, threat agents, attack vectors, exploitability, missing security controls, and the potential technical and business impact.

A vulnerability does not represent the same level of risk in every application. Its severity depends on the application's environment, the data it processes, and the business functions it supports.

## 2. Factors Influencing Application Security Risk

| Factor | Description |
|---|---|
| Threat Agents | Individuals or groups capable of exploiting application weaknesses. |
| Attack Vectors | Paths or methods through which an attacker can reach and exploit a weakness. |
| Exploitability | How easily a vulnerability can be exploited. |
| Missing Security Controls | Absence or ineffectiveness of security mechanisms. |
| Technical Impact | Effects on confidentiality, integrity, and availability. |
| Business Impact | Operational, financial, legal, and reputational consequences. |

## 3. OWASP Top 10:2025 Risk Ranking Methodology

OWASP uses application security testing data and vulnerability information to evaluate and rank security risk categories.

The 2025 methodology considers:

- Application vulnerability incidence rates.
- Testing coverage.
- Average exploitability scores.
- Average technical impact scores.
- Total vulnerability occurrences.

Exploitability and impact data were derived from CVSS v2 and CVSS v3 scores associated with CVEs mapped to relevant CWEs.

### Risk Score Formula

```text
Risk Score =

(Max Incidence Rate % × 1000)
+ (Max Coverage % × 100)
+ (Average Exploit × 10)
+ (Average Impact × 20)
+ (Total Occurrences / 10000)
```

The formula combines prevalence, testing coverage, exploitability, impact, and occurrences to help rank the categories.

**Important:** This is OWASP's methodology for ranking Top 10 categories, not a universal formula for calculating the risk of an individual vulnerability.

## 4. Understanding the Data Factors

| Data Factor | Meaning |
|---|---|
| CWEs Mapped | Number of Common Weakness Enumerations associated with a category. |
| Incidence Rate | Percentage of tested applications in which a mapped CWE was identified. |
| Weighted Exploit | Normalized average exploitability score derived from CVSS data. |
| Weighted Impact | Normalized average technical impact score derived from CVSS data. |
| Testing Coverage | Percentage of applications tested for a particular CWE. |
| Total Occurrences | Number of applications in which mapped CWEs were identified. |
| Total CVEs | Number of CVE records associated with the mapped CWEs in the NVD. |

### Important Terminology

- **CVE (Common Vulnerabilities and Exposures):** Identifies publicly disclosed cybersecurity vulnerabilities.
- **CWE (Common Weakness Enumeration):** Categorizes software and hardware weaknesses.
- **CVSS (Common Vulnerability Scoring System):** Provides a standardized method for assessing vulnerability severity.
- **NVD (National Vulnerability Database):** Provides vulnerability information, including CVE records and associated security data.

## 5. Practical Application in Security Assessments

When assessing an application, security professionals should consider:

1. Identify the application's attack surface and exposure.
2. Identify potential threat agents and attack vectors.
3. Determine whether security controls are implemented effectively.
4. Evaluate vulnerability exploitability.
5. Assess technical and business impact.
6. Prioritize findings based on application-specific risk.

### Example

Consider two applications with the same access-control weakness:

- **Application A:** A public information website with no sensitive user data.
- **Application B:** A healthcare application containing confidential patient records.

The same weakness could result in significantly different business impacts because of the sensitivity of the information and the application's purpose.

## 6. Key Takeaways

- Application security risk depends on both technical weaknesses and business context.
- Exploitability and impact are important factors in risk assessment.
- Testing coverage and incidence rate help understand vulnerability prevalence.
- CVE, CWE, CVSS, and NVD are important concepts in vulnerability research.
- OWASP Top 10 ranking methodology should not be confused with individual vulnerability risk scoring.

## 7. References

- [OWASP Top 10:2025 – What are Application Security Risks?](https://top10.owasp.org/2025/0x02_2025-What_are_Application_Security_Risks/)
- [OWASP Risk Rating Methodology](https://owasp.org/www-community/OWASP_Risk_Rating_Methodology)
- [NIST National Vulnerability Database](https://nvd.nist.gov/)
- [MITRE CWE](https://cwe.mitre.org/)
- [FIRST CVSS](https://www.first.org/cvss/)
