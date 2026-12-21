# Day 23 – Active Directory Attack Paths

## Purple Team | Active Directory Security Assessment

### 1. Project Overview

This lab focuses on identifying, analyzing, and demonstrating security weaknesses in an Active Directory (AD) environment that could potentially lead to privilege escalation and Domain Admin compromise.

The exercise simulates common Active Directory attack paths involving Kerberos authentication, service account misconfigurations, NTLM relay, credential exposure, and privileged group relationships.

The objective was to understand how attackers could exploit weaknesses in identity infrastructure and how defenders can detect, investigate, and remediate them.

### 2. Lab Objectives

- Collect and analyze Active Directory information.
- Identify attack paths leading to Domain Admin privileges.
- Detect risky group memberships and service account configurations.
- Understand Kerberos-based attacks, including Golden Ticket, Silver Ticket, Kerberoasting, and AS-REP Roasting.
- Demonstrate NTLM relay and credential exposure scenarios.
- Examine Kerberos relay and S4U2Self behavior.
- Develop a prioritized remediation plan.
- Preserve execution evidence and document findings.

### 3. Tools and Technologies Used

| Tool | Purpose |
|---|---|
| BloodHound | Active Directory relationship mapping and attack path analysis |
| Rubeus | Kerberos ticket operations and Kerberos security testing |
| Impacket | NTLM relay and credential assessment |
| krbrelayx | Kerberos relay and delegation-related testing |
| Neo4j | Backend graph database used by BloodHound |
| SHA-256 | Evidence integrity verification |
| Linux Lab Environment | Execution and investigation environment |

### 4. Lab Execution – Five Phases

#### Phase 1: BloodHound Data Collection & Import

**Objective:** Collect Active Directory information and identify relationships between users, computers, and privileged groups.

**Activities:**
- Imported the Active Directory dataset into BloodHound.
- Queried user accounts and their SAM account names.
- Analyzed membership relationships leading to Domain Admins.
- Identified potentially risky configurations and nested group memberships.

**Results:**
- 1,234 nodes imported.
- 3,456 relationships identified.
- 12 domains, 8 Domain Controllers, 234 users, and 67 groups reported.
- Multiple potential attack paths to Domain Admins identified.

#### Phase 2: Attack Path Visualization & Analysis

**Objective:** Map potential privilege escalation routes and prioritize high-risk paths.

**Activities:**
- Exported the attack path information into JSON format.
- Executed risk analysis using a threshold of 80.
- Identified high-risk relationships leading to Domain Admins.

**Results:**

Three high-risk paths were identified:

| Attack Path | Risk Score |
|---|---:|
| svc_kerberos → Domain Admins | 95 |
| john.doe → IT_Support → Domain Admins | 88 |
| backup_op → BackupOperators → Domain Admins | 82 |

These are lab-generated risk scores, not standardized CVSS ratings.

#### Phase 3: Kerberos Attacks – Golden Ticket, Silver Ticket & Roasting

**Objective:** Understand how Kerberos weaknesses and compromised service-account secrets could be abused.

**Activities:**
- Demonstrated Golden Ticket generation.
- Demonstrated Silver Ticket generation.
- Performed Kerberoasting against a service account.
- Performed AS-REP Roasting against an account with pre-authentication disabled.

**Results:**
- Golden Ticket artifact generated.
- Silver Ticket artifact generated.
- Kerberoasting hash capture reported.
- AS-REP Roasting hash capture reported.

These outputs demonstrate lab tool execution; successful password cracking or authenticated access was not independently established.

#### Phase 4: Impacket & krbrelayx Exploitation

**Objective:** Examine NTLM relay, credential exposure, and Kerberos relay scenarios.

**Activities:**
- Executed an NTLM relay demonstration using Impacket.
- Performed a SecretsDump operation against the lab Domain Controller.
- Examined Kerberos relay behavior using krbrelayx.
- Demonstrated S4U2Self-based ticket acquisition.

**Results:**
- NTLM relay session reported as established.
- SecretsDump reported extraction of 23 hashes.
- Kerberos relay session reported.
- TGS acquisition for the Administrator identity reported.

#### Phase 5: Remediation Plan & Evidence Submission

**Objective:** Document identified weaknesses, recommend corrective actions, and preserve investigation evidence.

**Activities:**
- Created the Day 23 remediation report.
- Documented misconfigurations and remediation priorities.
- Packaged the report and supporting evidence into a TAR.GZ archive.
- Generated a SHA-256 checksum for integrity verification.

**Result:**
- Remediation report created.
- Evidence archive generated.
- SHA-256 checksum recorded.

### 5. Key Security Findings

The lab identified the following security weaknesses:

| Finding | Risk |
|---|---|
| Unconstrained delegation on three servers | High |
| Kerberos pre-authentication disabled | High |
| SPN misconfiguration | High |
| Excessive group nesting (six levels) | Medium–High |
| Service account with Domain Admin privileges | Critical |
| Weak passwords on two accounts | High |

### 6. Recommended Remediation

1. Disable unnecessary unconstrained delegation across affected servers.
2. Enable Kerberos pre-authentication for service accounts where applicable.
3. Remove unnecessary service accounts from the Domain Admins group.
4. Review and correct SPN configurations.
5. Reduce excessive Active Directory group nesting.
6. Enforce strong, unique passwords and managed service-account credentials.
7. Monitor suspicious Kerberos ticket requests and authentication patterns.
8. Implement detections for NTLM relay, credential dumping, and privileged group modifications.
9. Conduct regular Active Directory attack path assessments.

### 7. MITRE ATT&CK Mapping

| Technique | Technique ID |
|---|---|
| Account Discovery | T1087 |
| Permission Groups Discovery | T1069 |
| Account Manipulation | T1098 |
| Kerberoasting | T1558.003 |
| AS-REP Roasting | T1558.004 |
| Golden Ticket | T1558.001 |
| Silver Ticket | T1558.002 |
| OS Credential Dumping | T1003 |
| Valid Accounts | T1078 |
| Scheduled Task/Job | T1053 |

*Mappings represent relevant techniques demonstrated or investigated in the lab; they do not imply that every technique was independently confirmed.*

### 8. Evidence and Deliverables

The following deliverables were prepared:

- Technical Proof of Concept (PoC) PDF.
- CISO Executive Report PDF.
- Tools, Commands & Investigation Approach Guide PDF.
- Day 23 remediation report.
- Active Directory attack path export.
- Execution screenshots for all five phases.
- Evidence archive and SHA-256 checksum.

### 9. Key Learnings

Through this exercise, I gained practical exposure to:

- Active Directory enumeration and relationship analysis.
- Identifying indirect privilege escalation paths.
- Understanding Kerberos authentication weaknesses.
- Recognizing risks associated with privileged service accounts.
- Understanding NTLM and Kerberos relay scenarios.
- Analyzing credential exposure risks.
- Prioritizing security findings based on potential impact.
- Translating technical findings into actionable remediation recommendations.
- Evidence preservation and security reporting.

### 10. Conclusion

This exercise demonstrated how multiple Active Directory misconfigurations can create interconnected paths toward highly privileged identities.

The key takeaway is that Active Directory security cannot be evaluated solely by reviewing individual accounts or groups. Understanding relationships, delegation, authentication mechanisms, and effective privileges is essential to identifying the actual attack surface.

The exercise reinforced the importance of least privilege, secure Kerberos configurations, managed service accounts, continuous monitoring, and regular attack path assessments.

---

**Project:** GrayOS – Day 23  
**Category:** Purple Team / Active Directory Security  
**Focus:** Attack Path Analysis, Kerberos Security, Credential Exposure & Remediation  
**Environment:** Controlled Lab Environment  
**Documentation:** Technical PoC | CISO Report | Investigation Guide
