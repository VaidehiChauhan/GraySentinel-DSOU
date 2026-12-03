# Day 12 – Kubernetes Security Audit | GraySentinel

## Overview

As part of the GraySentinel cybersecurity lab, Day 12 focused on performing a Kubernetes security audit to identify potential security weaknesses, exposed services, container image vulnerabilities, and Kubernetes configuration issues.

The objective was to understand how security misconfigurations in a Kubernetes environment can expose workloads and cluster components to potential attacks.

The exercise followed a practical security assessment workflow, from tool installation and environment preparation to scanning, report generation, remediation planning, and final submission.

## Objectives

- Assess Kubernetes cluster security.
- Identify exposed Kubernetes services and potential misconfigurations.
- Perform Kubernetes security benchmarking.
- Scan container images for known vulnerabilities.
- Generate a Software Bill of Materials (SBOM).
- Understand security findings and recommend remediation.
- Document the assessment process and findings.

## Tools Used

| Tool | Purpose |
|---|---|
| kube-hunter | Identifies potential security weaknesses in Kubernetes clusters |
| kube-bench | Checks Kubernetes configuration against CIS benchmarks |
| Trivy | Scans container images for vulnerabilities and misconfigurations |
| Syft | Generates Software Bill of Materials (SBOM) |
| Grype | Scans SBOM packages for known vulnerabilities |
| Bash | Automates the security audit workflow |
| Python | Supports report generation and processing |

## Lab Environment

| Parameter | Details |
|---|---|
| Assessment target | `192.168.1.100` |
| Container image | `nginx:latest` |
| Assessment platform | Kubernetes |
| Assessment type | Kubernetes security assessment |

## Assessment Workflow

### Phase 1 – Environment Setup

Prepared the assessment environment and installed the required security tools.

Activities:
- Updated package repositories.
- Installed Python and kube-hunter.
- Installed kube-bench.
- Installed Trivy.
- Installed Syft and Grype.
- Verified tool installations and versions.

### Phase 2 – Kubernetes Security Scanning

Performed security assessments using the installed tools.

Activities:
- Remote Kubernetes assessment using kube-hunter.
- Active pod-mode assessment using kube-hunter.
- Kubernetes CIS benchmark assessment using kube-bench.
- Container image vulnerability scanning using Trivy.
- SBOM generation using Syft.
- Vulnerability analysis of SBOM packages using Grype.

### Phase 3 – Report Generation

Worked on automating the assessment workflow using a Bash script.

The workflow was designed to:
- Execute the security assessment tools.
- Collect their outputs.
- Store scan results in an audit directory.
- Generate a consolidated HTML report through a Python reporting script.

**Note:** The individual JSON and HTML reports were part of the lab execution workflow but are not included as retained evidence files in this repository.

### Phase 4 – Findings and Remediation Planning

Reviewed the security issues identified during the exercise and documented recommended remediation actions.

Areas covered included:

- Kubernetes API server anonymous authentication.
- Kubelet API exposure.
- etcd network exposure and encryption.
- Containers running with root privileges.
- Container image vulnerabilities.
- Kubernetes Dashboard exposure.
- Excessive RBAC permissions.
- Secrets encryption at rest.
- Pod security controls.

The remediation recommendations are documented in the technical PoC.

### Phase 5 – Final Submission

Prepared the final submission documentation and packaged the audit output as part of the lab workflow.

The exercise also included archive creation, checksum generation, and submission notification.

## Key Security Observations

The kube-hunter scan output reported potential security weaknesses involving:

1. Kubelet API exposure on TCP port `10250`.
2. Kubernetes API anonymous access.
3. etcd network accessibility.
4. Kubernetes Dashboard exposure with default credentials.
5. Pod Security Policy configuration.
6. Secrets encryption at rest.

These observations are based on the scan output recorded during the exercise. The detailed JSON scan reports are not retained in the repository as separate evidence files.

## Documentation and Evidence

The repository contains the following retained deliverables:

```text
GraySentinel/
│
├── README.md
│
├── Documentation/
│   ├── Day12_CISO_Executive_Report.docx
│   └── Day12_Technical_Guided_PoC.docx
│
└── Evidence/
    └── Day12_Execution_Outputs.txt
```

### Documentation

- **CISO Executive Report:** High-level overview of the assessment, security observations, risks, and recommendations.
- **Technical Guided PoC:** Detailed explanation of the lab phases, commands, their purpose, execution outputs, findings, and remediation recommendations.
- **Execution Outputs:** Recorded terminal outputs from the lab execution.

**Evidence limitation:** Individual JSON scan reports, the generated HTML report, and a separate remediation Markdown file are not included as retained repository artifacts.

## Key Learnings

Through this exercise, I gained practical exposure to:

- Kubernetes security assessment.
- Identifying Kubernetes misconfigurations.
- Understanding CIS Kubernetes benchmarks.
- Container image vulnerability scanning.
- SBOM generation and software supply-chain visibility.
- Vulnerability analysis using Grype.
- Security assessment automation using Bash.
- Understanding Kubernetes security risks and remediation approaches.

## Conclusion

Day 12 provided practical exposure to Kubernetes security assessment, focusing on identifying configuration weaknesses, assessing container image vulnerabilities, and understanding the importance of securing Kubernetes workloads and cluster components.

The exercise helped connect Kubernetes security concepts with practical security assessment activities and strengthened my understanding of container and cloud-native security from a defensive security perspective.

---

**Project:** GraySentinel  
**Exercise:** Day 12 – Kubernetes Security Audit  
**Focus Area:** Kubernetes Security | Container Security | Vulnerability Assessment | Security Misconfiguration
