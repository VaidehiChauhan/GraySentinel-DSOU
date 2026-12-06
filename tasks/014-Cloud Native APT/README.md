# GraySentinel – Day 14: Cloud-Native APT Multi-Cloud Investigation

## Overview

Day 14 focuses on investigating a simulated Advanced Persistent Threat (APT) scenario across multiple cloud environments: **AWS, Microsoft Azure, and Google Cloud Platform (GCP)**.

The objective is to understand how an attacker could enumerate cloud resources, identify weaknesses in identity and access management, discover exposed services, and potentially move across cloud environments.

The lab combines cloud reconnaissance, identity enumeration, centralized logging, automated investigation, and security reporting.

## Objectives

- Set up AWS, Azure, and GCP command-line environments.
- Perform multi-cloud reconnaissance.
- Enumerate cloud identities, users, groups, service principals, and resources.
- Understand potential attack paths involving cloud identities and permissions.
- Explore centralized logging using the Elastic Stack.
- Automate investigation and reporting.
- Document security findings and remediation recommendations.

## Lab Environment

| Component | Tool |
|---|---|
| Operating System | Kali Linux |
| AWS | AWS CLI |
| Microsoft Azure | Azure CLI |
| Google Cloud | Google Cloud CLI |
| Cloud Attack Path Mapping | Stormspotter |
| Azure Enumeration | ROADrecon |
| Azure Data Collection | AzureHound |
| Password Spraying Simulation | MSOLSpray |
| Centralized Logging | Elastic Stack |
| Container Environment | Docker |
| Database for Stormspotter | Neo4j |
| Scripting | Bash, Python |

## Investigation Phases

### Phase 1 – Multi-Cloud Environment Setup

**Objective:** Prepare the environment for investigating cloud infrastructure across AWS, Azure, and GCP.

Activities:
- Update Kali Linux packages.
- Install AWS CLI.
- Install Azure CLI.
- Install Google Cloud CLI.
- Verify the installed tool versions.

The purpose of this phase is to establish the command-line access required to interact with the three cloud platforms.

### Phase 2 – Multi-Cloud Reconnaissance

**Objective:** Identify cloud resources, identities, permissions, and potential exposure points.

Tools used:
- AWS CLI
- Azure CLI
- Google Cloud CLI
- ROADrecon
- AzureHound
- MSOLSpray
- Stormspotter

Activities:
- Enumerate AWS S3 buckets, IAM users, and EC2 security groups.
- Enumerate Azure users, service principals, and directory information.
- Collect Azure identity data using ROADrecon and AzureHound.
- Explore GCP projects, compute instances, and storage buckets.
- Use Stormspotter to collect Azure AD data and visualize potential attack paths.
- Run the password-spraying exercise against the simulated lab environment.

**Observed Azure enumeration output:**
- 42 users discovered.
- 12 groups discovered.
- 8 service principals discovered.
- 15 application permissions reported.
- 3 conditional access policies reported.

The ROADrecon query also displayed accounts with administrative roles and security-enabled groups.

**Password-spraying exercise:**

The supplied terminal output reported:
- One account locked.
- One successful authentication.
- One account requiring MFA.
- One disabled account.
- One failed authentication.
- One valid credential reported by the tool.

These results demonstrate why password-spraying detection, account lockout monitoring, and MFA enforcement are important.

### Phase 3 – Elastic Stack: Centralized Logging

**Objective:** Establish a centralized logging architecture for collecting cloud security events.

The lab uses the Elastic Stack and Logstash to explore ingestion pipelines for:

- AWS CloudTrail logs.
- Azure Event Hubs.
- Google Cloud Pub/Sub.

The intended architecture is to collect logs from multiple cloud platforms and forward them to Elasticsearch for centralized investigation.

**Security value:**

Centralized logging helps SOC analysts correlate events across cloud environments, investigate suspicious authentication activity, and identify patterns that might not be visible when reviewing each cloud platform separately.

Note: The supplied lab instructions show the Logstash pipeline commands, but do not include confirmed ingestion or Elasticsearch indexing results.

### Phase 4 – APT Investigation Workflow

**Objective:** Automate the collection of security information and combine investigation activities into a repeatable workflow.

Activities:
- Create the GraySentinel APT investigation script.
- Execute the script.
- Run kube-bench to collect Kubernetes CIS benchmark results.
- Run kube-hunter to collect Kubernetes security findings.

This phase connects cloud investigation with Kubernetes security assessment.

**Important:** The supplied screenshots show the commands and workflow, but do not provide detailed kube-bench or kube-hunter findings. No specific Kubernetes vulnerability is claimed here.

### Phase 5 – Report Generation

**Objective:** Convert collected investigation information into structured documentation.

Planned outputs:
- `graysentinel-apt-report.md`
- `investigation-summary.txt`

These files are intended to document the investigation, findings, and remediation recommendations.

### Phase 6 – PoC Summary and Submission

**Objective:** Package the investigation outputs and prepare the final submission.

Activities:
- Create an achievement checklist.
- Create the final submission summary.
- Package the investigation directory into a compressed archive.
- Generate a SHA-256 checksum.
- Submit the package through the lab's configured email workflow.

The final archive is named:

`apt-investigation-complete.tar.gz`

The SHA-256 checksum is intended to help verify that the packaged evidence has not changed.

## Key Security Observations

| Observation | Security Significance |
|---|---|
| Administrative accounts identified | Privileged identities require stronger monitoring and protection. |
| Service principals enumerated | Application identities can create additional attack paths if overprivileged. |
| Application permissions discovered | Excessive permissions may increase the impact of a compromised application. |
| Conditional access policies enumerated | Policy gaps may allow unauthorized access. |
| One valid credential reported by password-spraying tool | Requires investigation, credential rotation, and MFA verification. |
| Stormspotter collected Azure directory data | Graph-based analysis can help identify relationships and potential attack paths. |

These are observations from the supplied lab output, not confirmation of a successful compromise or complete multi-cloud attack.

## MITRE ATT&CK Relevance

The activities are related to the following ATT&CK techniques:

| Technique | ID | Relevance |
|---|---|---|
| Cloud Infrastructure Discovery | T1580 | Discovering cloud resources |
| Cloud Service Discovery | T1526 | Identifying cloud services |
| Account Discovery | T1087 | Enumerating user and service accounts |
| Permission Groups Discovery | T1069 | Identifying privileged groups |
| Cloud Accounts | T1078.004 | Understanding cloud account abuse |
| Password Spraying | T1110.003 | Testing password-based authentication weaknesses |
| Valid Accounts | T1078 | Investigating the use of valid credentials |

These mappings describe the techniques relevant to the lab activities; they do not establish that an attacker successfully performed every technique.

## Recommended Remediation

1. Enforce MFA for all privileged and administrative accounts.
2. Apply least-privilege access to users, groups, and service principals.
3. Review application permissions and remove unnecessary privileges.
4. Monitor repeated authentication failures and password-spraying patterns.
5. Review conditional access policies regularly.
6. Rotate credentials exposed during lab execution.
7. Enable cloud audit logging across AWS, Azure, and GCP.
8. Centralize logs and monitor suspicious cross-cloud activity.
9. Secure Kubernetes API access and follow CIS benchmark recommendations.
10. Regularly review service identities, access keys, and role assignments.


## Learning Outcomes

Through this lab, I explored:

- Multi-cloud security assessment.
- Cloud identity and permission enumeration.
- Azure attack-path investigation.
- Password-spraying detection and its security implications.
- Cloud logging architecture.
- Elastic Stack and Logstash ingestion concepts.
- Automated investigation workflows.
- Evidence handling and security reporting.

## Conclusion

Day 14 demonstrates how a SOC or cloud security analyst can approach a multi-cloud investigation by combining reconnaissance, identity analysis, attack-path mapping, centralized logging, and structured reporting.

The broader objective is to understand how cloud identities, permissions, and infrastructure relationships can create opportunities for attackers—and how defenders can identify, investigate, and reduce those risks.

**Project:** GraySentinel  
**Lab:** Week 2 Capstone – Cloud-Native APT  
**Focus:** Multi-Cloud Investigation  
**Environment:** Kali Linux
