# GraySentinel – Day 13: Azure AD & Microsoft Entra ID Attacks

## Project Overview

Day 13 focuses on understanding and mapping attack paths in Microsoft Azure Active Directory (Azure AD), now known as Microsoft Entra ID.

The lab uses multiple security tools to enumerate identity information, identify potentially risky configurations, simulate password-spraying activity in a controlled environment, and visualize relationships between users, groups, and service principals.

The objective is to understand how weaknesses in identity security can create opportunities for privilege escalation and unauthorized access.

> **Disclaimer:** This project is for authorized cybersecurity training and lab use only. All testing must be performed against environments for which explicit permission has been granted. Credentials and sensitive tenant information should not be published.

---

## Objectives

- Set up an Azure AD security assessment environment.
- Install and configure the required security tools.
- Enumerate users, groups, and service principals.
- Identify potentially privileged accounts and risky identity configurations.
- Understand password-spraying detection through controlled lab output.
- Collect Azure AD data and visualize relationships using Stormspotter.
- Document potential attack paths and remediation recommendations.
- Generate and package assessment evidence.

---

## Tools Used

| Tool | Purpose |
|---|---|
| Stormspotter | Visualizes Azure AD relationships and potential attack paths |
| AzureHound | Collects Azure AD data for relationship analysis |
| ROADrecon | Enumerates Azure AD users, groups, and service principals |
| ROADtx | Supports token-related Azure AD research and testing |
| MSOLSpray | Used for controlled password-spraying simulation |
| Neo4j | Stores graph data used by Stormspotter |
| Python / Pipenv | Manages Python dependencies and execution environment |
| Kali Linux | Lab operating system |

---

## Lab Structure

The assessment was completed in five phases.

### Phase 1 – Environment Setup

**Objective:** Prepare the Kali Linux environment and install the tools required for Azure AD security assessment.

Activities:
- Update the package repository.
- Start the Neo4j database container.
- Download the Stormspotter repository.
- Configure the Python environment using Pipenv.
- Install AzureHound, ROADrecon, ROADtx, and MSOLSpray dependencies.
- Verify tool availability.

**Outcome:** The required tools and supporting environment were installed and prepared for assessment.

### Phase 2 – Enumeration & Attack Mapping

**Objective:** Collect identity information and identify relationships that could reveal security weaknesses.

Activities:
- Authenticate to the lab tenant using ROADrecon.
- Enumerate users, groups, and service principals.
- Query for potentially privileged accounts.
- Generate an HTML enumeration report.
- Collect Azure AD data using AzureHound.
- Run the controlled MSOLSpray lab exercise.
- Collect Azure AD information using Stormspotter.
- Start the Stormspotter backend and frontend.

**Observed results from the lab:**
- 42 users identified.
- 12 groups identified.
- 8 service principals identified.
- 15 application permissions reported by ROADrecon.
- 3 conditional access policies reported.
- The controlled password-spraying exercise reported one valid credential.

The password-spraying result is a lab observation, not proof that the same credential would work in another environment.

### Phase 3 – Report Generation

**Objective:** Automate the collection and consolidation of assessment results.

Activities:
- Create a Bash audit script.
- Execute ROADrecon enumeration and report generation.
- Execute AzureHound data collection.
- Run the Python report-generation script.
- Generate the consolidated HTML report.

**Outcome:** The terminal showed successful completion of the audit script and generation of `graysentinel-azure-report.html`.

### Phase 4 – PoC Summary & Remediation

**Objective:** Document the security weaknesses and explain how they could affect an organization.

The lab remediation table documented eight potential misconfigurations:

| # | Misconfiguration | Severity recorded | Recommended action |
|---|---|---|---|
| 1 | Global Admin with No MFA | Critical | Enforce MFA |
| 2 | Service Principal High Privileges | Critical | Apply least privilege |
| 3 | App Permissions Over-granted | High | Review application permissions |
| 4 | Guest Users with Admin Roles | High | Remove unnecessary guest admin roles |
| 5 | Weak Conditional Access | Medium | Require MFA and strengthen policies |
| 6 | Legacy Authentication Enabled | High | Disable legacy authentication |
| 7 | PIM Not Used | Medium | Enable Privileged Identity Management |
| 8 | Azure AD Connect Sync Weak | Critical | Secure synchronization accounts and enforce MFA |

**Important:** These are items recorded in the lab's remediation table. They should be treated as assessment findings requiring validation against the underlying tenant configuration before being reported as confirmed vulnerabilities.

### Phase 5 – Final Submission

**Objective:** Package the assessment outputs and prepare the final submission.

Activities:
- Create the final submission summary.
- Archive the generated audit directory.
- Calculate a SHA-256 checksum.
- Execute the lab's submission email command.

**Outcome:** The terminal showed that `azure_audit_complete.tar.gz` was created, a SHA-256 checksum was printed, and the simulated submission command reported success.

---

## Key Observations

The lab demonstrated why identity security is important in cloud environments.

Key areas requiring attention include:

- Privileged accounts without MFA.
- Excessive permissions assigned to service principals.
- Over-permissioned application registrations.
- Guest accounts with administrative privileges.
- Weak Conditional Access policies.
- Legacy authentication.
- Lack of Privileged Identity Management.
- Weakly secured directory synchronization accounts.

These weaknesses can increase the risk of account compromise, privilege escalation, and unauthorized access to cloud resources.

---

## Evidence & Deliverables

The following items are associated with the Day 13 lab:

### Documentation
- `Day13_Azure_Entra_CISO_Executive_Report.docx` – Executive-level summary of the assessment.
- `Day13_Azure_Entra_Technical_Guided_PoC_Revised_No_Screenshots.docx` – Detailed technical walkthrough covering all five phases, objectives, vision, reasoning, commands, and findings.

### Execution Evidence
- Terminal screenshots showing tool installation and version checks.
- ROADrecon enumeration outputs.
- AzureHound collection output.
- MSOLSpray lab output.
- Stormspotter startup output.
- Audit script execution and report-generation output.
- Remediation table and achievement checklist.
- Archive creation and checksum output.

### Generated Lab Artifacts

The terminal transcript and archive listing show the following generated files:

- `roadrecon-users.json`
- `roadrecon-groups.json`
- `roadrecon-sp.json`
- `azurehound-data.json`
- `msolspray-results.txt`
- `graysentinel-azure-report.html`

The files should be included in the repository only if you have retained the actual files and verified their contents. A screenshot showing their generation is not a substitute for the original report file.

---

## Learning Outcomes

Through this exercise, I explored:

1. Azure AD and Microsoft Entra ID enumeration.
2. Identification of users, groups, and service principals.
3. The importance of MFA and Conditional Access.
4. Risks associated with excessive application permissions.
5. Password-spraying detection and its security implications.
6. Azure identity relationship mapping.
7. The use of Stormspotter and Neo4j for attack-path visualization.
8. Security reporting and remediation documentation.

---

## Conclusion

Day 13 provided practical exposure to cloud identity security assessment.

The exercise connected identity enumeration, permission analysis, controlled attack simulation, and attack-path visualization into one assessment workflow.

From a SOC and security operations perspective, understanding these identity relationships helps analysts investigate suspicious authentication activity, identify risky privileges, and recommend preventive controls.

**Project:** GraySentinel  
**Lab:** Day 13 – Azure AD & Entra ID Attacks  
**Focus:** Identity Enumeration, Attack-Path Mapping, and Security Assessment
