# Day 11 – Cloud Misconfiguration Detection & AWS Security Auditing

**Project:** GraySentinel – Cloud Security Assessment  
**Case:** NET-2026-011  
**Domain:** Cloud Security | AWS Security | Cloud Misconfiguration Detection  
**Focus:** AWS S3, IAM, EC2, RDS, Cloud Security Posture Management (CSPM)

---

## 1. Executive Summary

Day 11 focused on identifying security misconfigurations in an AWS cloud environment using automated cloud security assessment tools.

The objective was to audit AWS resources, identify publicly exposed storage, review IAM permissions, detect insecure configurations and generate actionable security recommendations.

Multiple tools were used to assess the cloud environment, consolidate findings, generate reports and prepare remediation documentation.

The exercise followed a five-phase cloud security auditing workflow, from environment setup to final evidence submission.

## 2. Objectives

- Configure AWS CLI and establish an authenticated AWS audit environment.
- Identify publicly accessible S3 buckets and insecure bucket policies.
- Audit IAM users, roles and permissions.
- Discover cloud misconfigurations using automated security tools.
- Generate HTML, JSON and CSV security reports.
- Document findings and prepare remediation recommendations.
- Package audit evidence and generate a SHA-256 checksum.

## 3. Tools & Technologies Used

| Tool | Purpose |
|---|---|
| AWS CLI | Interact with AWS services and configurations |
| Pacu | AWS exploitation and security auditing framework |
| ScoutSuite | Multi-cloud security auditing and configuration assessment |
| CloudSploit | Automated cloud security configuration scanning |
| Python 3 | Generate and process security reports |
| Node.js & npm | Install and run CloudSploit |
| Linux Terminal | Execute commands and manage audit evidence |

## 4. Lab Execution – Five Phases

### Phase 1: Environment Setup

**Objective:** Install and configure the tools required for AWS security auditing.

Activities:
- Updated Linux package repositories.
- Installed AWS CLI and verified installation.
- Configured AWS CLI using a dedicated GraySentinel profile.
- Installed Pacu.
- Installed ScoutSuite.
- Cloned and installed CloudSploit.
- Created the cloud audit working directory.

**Key commands:**
```bash
sudo apt-get update
sudo apt-get install awscli -y
aws --version
aws configure --profile graysentinel

sudo apt install pipx -y
pipx install git+https://github.com/RhinoSecurityLabs/pacu.git

sudo apt install scoutsuite -y
git clone https://github.com/nccgroup/ScoutSuite.git

sudo apt install nodejs npm -y
git clone https://github.com/aquasecurity/cloudsploit.git

cd cloudsploit && npm install
mkdir -p ~/cloud_audit
```

**Outcome:** Prepared the AWS security auditing environment and installed the required assessment tools.

### Phase 2: Scanning & Detection

**Objective:** Identify AWS cloud misconfigurations across different services.

Activities:
- Checked S3 public access block settings.
- Reviewed S3 bucket policy status.
- Enumerated AWS resources using Pacu.
- Audited IAM users.
- Enumerated S3 buckets.
- Performed broader AWS enumeration.
- Ran ScoutSuite against S3, IAM, EC2 and RDS.
- Executed CloudSploit for additional security checks.

**Key commands:**
```bash
aws s3api get-public-access-block --bucket your-bucket-name

aws s3api get-bucket-policy-status --bucket your-bucket-name

aws s3 ls --profile graysentinel

aws s3api get-bucket-acl --bucket your-bucket-name

pacu
new_session graysentinel_audit

run iam__enum_users
run s3__enum_buckets
run aws__enum_all

scout aws --profile graysentinel --services s3 iam ec2 rds

scout aws --profile graysentinel

node index.js --cloud aws --profile graysentinel
```

**Security areas investigated:**
- Publicly accessible S3 buckets.
- Insecure bucket policies and ACLs.
- IAM user and permission configurations.
- EC2 security configurations.
- RDS security configurations.

**Outcome:** Performed cloud resource enumeration and security configuration assessments.

### Phase 3: Report Generation

**Objective:** Convert assessment findings into structured security reports.

Activities:
- Reviewed ScoutSuite-generated reports.
- Opened the HTML report for visual inspection.
- Generated JSON and CSV reports using Python.
- Created a consolidated GraySentinel cloud audit report.
- Created a remediation script.
- Executed the remediation script.

**Key commands:**
```bash
ls ~/ScoutSuite-report/

firefox ~/ScoutSuite-report/scoutsuite-report.html

python3 graysentinel_cloud_report.py findings.json json

python3 graysentinel_cloud_report.py findings.json csv

cat > graysentinel_report.json <<EOF
...
EOF

cat > remediation_script.sh <<EOF
...
EOF

chmod +x remediation_script.sh

./remediation_script.sh
```

**Outcome:** Generated structured security reports and prepared a remediation script for addressing identified misconfigurations.

### Phase 4: PoC Summary & Remediation

**Objective:** Consolidate findings, document achievements and organize the audit evidence.

**Commands:**
```bash
cat > findings_summary.md <<EOF
...
EOF

cat > achievement_checklist.md <<EOF
...
EOF

tree graysentinel_cloud_audit/

echo "Rank: Cyber Commando"
```

Activities:
- Created a findings summary.
- Documented completed lab activities.
- Displayed the project directory structure.
- Recorded the lab achievement status.

**Outcome:** Organized the assessment documentation and prepared a structured summary of the work performed.

### Phase 5: Final Submission

**Objective:** Package the assessment evidence, verify file integrity and submit the deliverables.

**Commands:**
```bash
cat > final_submission.md <<EOF
...
EOF

tar -czvf cloud_audit_complete.tar.gz graysentinel_cloud_audit/

sha256sum cloud_audit_complete.tar.gz

echo "Day 11 Cloud Audit complete." | mail -s "Day 11 Submission" marcus@graysentinel.com
```

Activities:
- Created the final submission document.
- Compressed the audit directory into a TAR.GZ archive.
- Generated a SHA-256 checksum.
- Sent the submission notification.

**Outcome:** Prepared the final cloud audit evidence package for submission.

## 5. Security Areas Covered

| Security Area | What Was Audited |
|---|---|
| Amazon S3 | Public access, bucket policies and ACLs |
| IAM | Users, roles and permission configurations |
| EC2 | Instance security configurations |
| RDS | Database security configurations |
| Cloud Security | Misconfigurations and exposure risks |
| Evidence Integrity | Archive packaging and SHA-256 verification |

## 6. Key Learning Outcomes

Through this exercise, I gained practical exposure to:

1. AWS CLI configuration and cloud resource interaction.
2. AWS S3 security assessment and public access validation.
3. IAM enumeration and permission auditing.
4. Cloud security posture assessment using ScoutSuite.
5. AWS security auditing using Pacu.
6. Automated cloud misconfiguration scanning using CloudSploit.
7. Generating structured security reports using Python.
8. Documenting remediation procedures.
9. Evidence packaging and integrity verification.

## 7. Evidence & Deliverables

The final audit package includes the following deliverables, subject to their presence in the generated archive:

- ScoutSuite HTML security report.
- ScoutSuite JSON findings.
- Cloud audit JSON report.
- Cloud audit CSV report.
- Findings summary.
- Achievement checklist.
- Remediation script.
- Final submission document.
- Supporting scan outputs and evidence.

**Final archive:**
`cloud_audit_complete.tar.gz`

**Integrity verification:**
`sha256sum cloud_audit_complete.tar.gz`

## 8. Important Security Recommendations

- Enable S3 Block Public Access wherever public access is not required.
- Review bucket policies and ACLs regularly.
- Apply least-privilege IAM permissions.
- Remove unused IAM users, credentials and access keys.
- Restrict EC2 security group exposure.
- Secure RDS databases and restrict inbound connectivity.
- Enable appropriate cloud logging and monitoring.
- Reassess cloud configurations periodically.
- Validate every remediation through a fresh security scan.

## 9. Conclusion

Day 11 demonstrated an end-to-end AWS cloud security auditing workflow.

The exercise covered environment preparation, cloud resource enumeration, automated security scanning, findings generation, remediation documentation and evidence packaging.

It provided practical experience with tools commonly used in cloud security assessments and helped strengthen my understanding of AWS misconfiguration risks and cloud security posture management.

---

**Project:** GraySentinel  
**Lab:** Day 11 – Cloud Misconfiguration Detection  
**Focus:** AWS Security Auditing & Cloud Misconfiguration Detection
