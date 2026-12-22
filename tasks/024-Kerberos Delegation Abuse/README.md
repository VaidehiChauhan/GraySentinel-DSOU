# GrayOS – Day 24: Kerberos Delegation Abuse

## Project Overview

This lab focuses on understanding and demonstrating Kerberos delegation abuse in an Active Directory environment.

The objective was to identify misconfigured delegation settings, demonstrate how attackers can abuse Kerberos tickets to impersonate privileged users, simulate credential extraction techniques, and develop detection rules and remediation strategies.

The exercise follows a five-phase attack simulation, covering enumeration, exploitation, ticket manipulation, credential extraction, and defensive detection.

**Lab:** GrayOS – Day 24  
**Topic:** Kerberos Delegation Abuse  
**Environment:** Simulated Active Directory Domain  
**Domain:** `corp.local`  
**Target Domain Controller:** `dc.corp.local`  
**Assessment Type:** Purple Team / Adversary Emulation

---

## Objectives

- Identify unconstrained and constrained Kerberos delegation configurations.
- Discover potentially vulnerable service accounts and computers.
- Understand the abuse of Kerberos Ticket Granting Tickets (TGTs).
- Demonstrate Golden Ticket and Silver Ticket-related attack concepts.
- Simulate S4U2Self and S4U2Proxy abuse.
- Understand Kerberos ticket extraction and DCSync techniques.
- Develop detection rules for suspicious Kerberos activity.
- Document security weaknesses and recommend remediation measures.

---

## Tools & Technologies Used

| Tool | Purpose |
|---|---|
| BloodHound | Active Directory enumeration and attack path analysis |
| Rubeus | Kerberos ticket enumeration and manipulation |
| krbrelayx | Kerberos delegation abuse simulation |
| Mimikatz | Kerberos ticket extraction and DCSync simulation |
| Impacket | NTLM relay and credential extraction simulation |

---

## Lab Execution – Five Phases

### Phase 1: Enumeration of Delegation Settings

**Objective:** Identify accounts and systems configured with Kerberos delegation.

Activities performed:
- Enumerated delegation settings using Rubeus.
- Identified unconstrained delegation accounts.
- Queried Active Directory computer objects using BloodHound.
- Identified service accounts and systems with potentially risky delegation configurations.

**Key Findings:**
- `svc_web` was identified with unconstrained delegation.
- `svc_app` was identified with constrained delegation.
- `dc01` was also identified with unconstrained delegation.
- Three computer objects were reported by the BloodHound query.

### Phase 2: Unconstrained Delegation Exploitation

**Objective:** Demonstrate the security implications of unconstrained delegation.

Activities performed:
- Simulated Kerberos ticket capture using krbrelayx.
- Retrieved available Kerberos tickets.
- Identified tickets belonging to privileged and service accounts.
- Imported a captured Administrator ticket using Rubeus.

**Key Findings:**
- Administrator TGT capture was reported by the lab.
- Three Kerberos tickets were identified.
- Ticket import completed successfully.

### Phase 3: S4U2Self & S4U2Proxy Attacks

**Objective:** Demonstrate how service accounts with delegation privileges can be abused to impersonate other identities.

Activities performed:
- Simulated S4U2Self abuse using Rubeus.
- Requested a service ticket for the Administrator account.
- Simulated S4U2Proxy to access HTTP and CIFS services.
- Examined the resulting Kerberos service tickets.

**Key Findings:**
- Administrator impersonation was successfully simulated.
- HTTP service ticket acquisition was reported successful.
- CIFS service ticket acquisition was reported successful.

### Phase 4: Ticket Extraction & DCSync

**Objective:** Understand the risks associated with privileged Kerberos ticket access and directory replication permissions.

Activities performed:
- Exported available Kerberos tickets using Mimikatz.
- Simulated DCSync against Administrator and krbtgt accounts.
- Observed the reported extraction of NTLM hashes.
- Used Impacket to simulate domain hash extraction.

**Key Findings:**
- 12 Kerberos tickets were reported as exported.
- Administrator and krbtgt hash extraction was reported successful.
- Impacket reported extraction of 23 hashes.

### Phase 5: Detection Rules & Report Submission

**Objective:** Document the attack chain and establish detection opportunities.

Activities performed:
- Created `day24_detection_rules.md`.
- Created `day24_attack_report.md`.
- Documented suspicious Kerberos activity and relevant Windows Event IDs.
- Packaged the lab evidence.
- Generated a SHA-256 checksum for evidence integrity verification.

**Detection Coverage:**

| Detection Area | Windows Event ID |
|---|---|
| Kerberos TGT requests | 4768 |
| Kerberos service ticket requests | 4769 |
| Directory Service Access / replication activity | 4662 |

Additional detection logic should correlate ticket options, service names, account context, replication permissions and unusual authentication patterns.

---

## Key Security Findings

The lab demonstrated several high-risk Active Directory security weaknesses:

1. **Unconstrained Delegation:** Can expose privileged Kerberos tickets and increase the risk of account impersonation.
2. **Excessive Service Account Privileges:** Overprivileged service accounts can provide an attacker with paths to sensitive resources.
3. **Kerberos Ticket Abuse:** Stolen or forged tickets can facilitate unauthorized access.
4. **S4U Abuse:** Misconfigured delegation can allow service accounts to request tickets on behalf of other identities.
5. **DCSync Abuse:** Excessive directory replication permissions can expose domain credential material.
6. **Insufficient Monitoring:** Suspicious ticket requests and directory replication activity require continuous monitoring.

---

## MITRE ATT&CK Mapping

| Technique | Technique ID |
|---|---|
| Account Discovery | T1087 |
| Domain Trust Discovery | T1482 |
| Kerberoasting | T1558.003 |
| Steal or Forge Kerberos Tickets | T1558 |
| DCSync | T1003.006 |
| Use Alternate Authentication Material | T1550 |

*Note: These mappings describe relevant attack behaviors demonstrated or discussed in the lab; they do not imply that every technique was independently validated.*

---

## Recommended Remediation

### Priority 1 – Immediate Actions
- Disable unconstrained delegation wherever it is not operationally required.
- Remove unnecessary privileged permissions from service accounts.
- Restrict directory replication permissions.
- Rotate the krbtgt account password following an appropriately planned compromise-response procedure.

### Priority 2 – Configuration Hardening
- Review constrained delegation configurations.
- Enable Kerberos pre-authentication wherever applicable.
- Implement strong service account passwords and managed service accounts.
- Review privileged accounts and membership of sensitive AD groups.
- Apply the Protected Users security group where appropriate.

### Priority 3 – Monitoring & Detection
- Monitor Windows Security Events 4768, 4769 and 4662.
- Investigate unusual service ticket requests.
- Alert on suspicious directory replication activity.
- Monitor delegation configuration changes.
- Correlate authentication events with service account behavior.

---

## Evidence & Deliverables

The following artifacts were generated during the exercise:

| Artifact | Description |
|---|---|
| `day24_detection_rules.md` | Detection logic for Kerberos abuse |
| `day24_attack_report.md` | Complete attack simulation report |
| `tickets/` | Exported Kerberos ticket artifacts |
| `krbrelayx_logs/` | Kerberos relay simulation logs |
| `rubeus_logs/` | Rubeus execution evidence |
| `impacket_hashes.txt` | Lab-generated credential extraction output |
| `day24_evidence.tar.gz` | Consolidated evidence archive |

**Evidence Integrity:** SHA-256 checksum generated for `day24_evidence.tar.gz`.

---

## Conclusion

This exercise demonstrated how insecure Kerberos delegation configurations can create significant security risks within an Active Directory environment.

The lab covered the complete progression from delegation enumeration to ticket abuse simulation, privileged identity impersonation, credential extraction, and defensive detection.

The most important takeaway is that Kerberos delegation must be configured according to the principle of least privilege. Service accounts should not possess unnecessary delegation or directory replication permissions.

Continuous monitoring of Kerberos authentication events, combined with regular Active Directory security assessments, can significantly reduce the risk of identity-based attacks.

---

## Disclaimer

This project was conducted in a controlled, simulated cybersecurity lab environment for educational, defensive security research and purple-team training purposes.

All attack simulations were performed against designated lab infrastructure. No unauthorized production systems or real organizational accounts were targeted.

**Project:** GrayOS – Day 24  
**Focus:** Active Directory Security | Kerberos | Identity Threat Detection | Purple Team Operations
