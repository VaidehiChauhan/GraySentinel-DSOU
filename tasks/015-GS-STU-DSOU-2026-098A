# GraySentinel – Day 15: EDR Mastery
## Velociraptor | osquery | Atomic Red Team | Wazuh

### Project Overview

Day 15 focuses on Endpoint Detection and Response (EDR) and practical threat hunting.

The objective was to deploy Velociraptor, investigate suspicious and hidden processes, execute controlled Red Team tests, and configure Wazuh SIEM with custom detection rules.

This exercise demonstrates how a SOC analyst can investigate suspicious endpoint activity, identify potentially malicious process behaviour, validate detection capabilities, and centralize security monitoring.

### Objectives

- Deploy and configure Velociraptor for endpoint monitoring and digital forensics.
- Create VQL queries to investigate suspicious processes and potential process injection.
- Install osquery and perform SQL-based endpoint investigations.
- Identify suspicious PowerShell execution, processes running from temporary directories, and unusual parent-child process relationships.
- Execute Atomic Red Team tests to simulate attacker techniques.
- Configure Wazuh Manager and create custom detection rules.
- Consolidate investigation outputs into a final evidence package.

### Tools Used

| Tool | Purpose |
|---|---|
| Velociraptor | Endpoint monitoring, digital forensics and VQL-based hunting |
| osquery | SQL-based endpoint investigation |
| Atomic Red Team | Controlled simulation of adversary techniques |
| Atomic Operator | Execution of Atomic Red Team tests |
| Wazuh | SIEM monitoring and custom alert rules |
| Kali Linux | Lab environment |
| Python | Automation and test execution |
| Bash | Audit and investigation scripting |

### Lab Phases

#### Phase 1 – Velociraptor Deployment

Installed Velociraptor v0.7.2 and generated its server configuration.

The lab included:
- Downloading and configuring the Velociraptor binary.
- Starting the frontend.
- Generating client configuration.
- Generating a Windows client installer.
- Preparing the environment for endpoint process collection.

**Objective:** Establish an endpoint investigation platform that can collect process and system information from monitored machines.

#### Phase 2 – Hidden Process Hunting

Created three VQL hunting queries:

1. `process_hunt.vql` – Searches for suspicious scripting processes and encoded commands.
2. `injection_hunt.vql` – Searches for processes whose executable path is not backed by an existing file.
3. `ld_preload_hunt.vql` – Searches for Linux processes using the `LD_PRELOAD` environment variable.

The lab also attempted to collect the `Windows.System.Pslist` artifact.

**Objective:** Understand how threat hunters investigate suspicious processes, process injection indicators and Linux library-preloading activity.

#### Phase 3 – osquery: OS as a Database

Installed osquery v5.12.1 and performed SQL-based process investigations.

The queries identified:

- PowerShell running with an encoded command.
- A `svchost.exe` process running from a user's temporary directory.
- Microsoft Word spawning PowerShell as a child process.

**Objective:** Use structured endpoint data to identify suspicious execution patterns that may indicate malicious activity.

#### Phase 4 – Atomic Operator: Red Team Testing

Installed Atomic Operator and cloned the Atomic Red Team repository.

Executed two ATT&CK techniques:

| Technique | Description |
|---|---|
| T1059.001 | PowerShell |
| T1055 | Process Injection |

The execution output reported that both tests completed and cleanup was performed.

**Objective:** Simulate attacker behaviour in a controlled lab and use the activity to assess endpoint detection capabilities.

#### Phase 5 – Wazuh SIEM and Complete Hunt

Installed and started Wazuh Manager.

Created three custom rules:

| Rule ID | Detection Purpose | Level |
|---|---|---|
| 100010 | PowerShell encoded command | 10 |
| 100011 | Executable running from Temp directory | 8 |
| 100012 | Potential process injection | 12 |

Restarted Wazuh Manager to apply the custom rules.

A Bash script named `graysentinel-edr-hunt.sh` was created to organize the investigation workflow and save outputs.

**Objective:** Centralize endpoint security monitoring and create custom detection logic for suspicious process activity.

### Key Findings

The osquery execution output recorded three suspicious process patterns:

| Finding | Observation | Severity recorded in lab report |
|---|---|---|
| Encoded PowerShell | PowerShell process used an encoded command | Critical |
| Process from Temp | `svchost.exe` executed from a user Temp directory | High |
| Suspicious parent-child process | `winword.exe` spawned `powershell.exe` | Medium |

**Why these findings matter:**

- Encoded PowerShell can conceal commands and scripts from casual inspection.
- Executables running from temporary directories may indicate masquerading or unauthorized execution.
- Office applications spawning scripting engines can be a sign of malicious document activity.

These are suspicious indicators that require investigation; they are not, by themselves, proof of compromise.

### MITRE ATT&CK Mapping

| Technique ID | Technique | Lab Activity |
|---|---|---|
| T1059.001 | PowerShell | Encoded PowerShell investigation and Atomic test |
| T1055 | Process Injection | Atomic Red Team process injection test |

### Evidence and Deliverables

The execution record lists the following files inside the generated archive:

```text
edr-mastery-complete.tar.gz
└── edr-hunt-20260822/
    ├── osquery-suspicious.json
    ├── atomic-test.log
    ├── wazuh-status.json
    ├── edr_report.md
    └── achievement_checklist.md
```

Additional files created during the workflow:

- `process_hunt.vql`
- `injection_hunt.vql`
- `ld_preload_hunt.vql`
- `run_atomic_test.py`
- `local_rules.xml`
- `graysentinel-edr-hunt.sh`
- `final_submission.md`

The execution record shows that the archive was created and a SHA-256 checksum was generated.

**Recorded SHA-256:**

```text
a1b2c3d4e5f678901234567890123456789012345678901234567890123456789
```

### Validation Notes and Limitations

The following points should be considered before treating this lab as a fully validated EDR deployment:

1. The Velociraptor commands show frontend startup messages, but successful Windows client enrollment and endpoint connectivity are not independently demonstrated.
2. The VQL queries were created, but their actual execution results are not included.
3. The osquery output contains Windows process paths while the displayed osquery platform is Kali Linux. This should be verified against the actual Windows endpoint.
4. Atomic test execution was reported as successful, but corresponding Wazuh alerts are not shown.
5. The Wazuh custom rules were created and the manager restarted, but successful rule matching and alert generation were not demonstrated.
6. The automated Bash script prints a Velociraptor collection phase message but does not contain a Velociraptor collection command. Its demonstrated collection command is the osquery query.
7. The Wazuh API check uses `admin:admin`; real deployments should use securely managed credentials and avoid hardcoding passwords.

These limitations are important because installing a tool or creating a detection rule does not automatically prove that endpoint telemetry is being collected or alerts are being generated.

### Learning Outcomes

Through this exercise, I practised:

- Endpoint process investigation.
- VQL query creation.
- SQL-based threat hunting with osquery.
- Identification of suspicious PowerShell activity.
- Investigation of unusual process execution paths.
- Parent-child process analysis.
- Adversary technique simulation using Atomic Red Team.
- Custom Wazuh detection rule creation.
- Basic automation of an EDR investigation workflow.

### Conclusion

Day 15 provided practical exposure to endpoint detection and response workflows.

The exercise connected endpoint visibility, process investigation, adversary simulation and SIEM detection into one investigation workflow.

The key takeaway is that effective threat hunting requires more than running tools: analysts must validate telemetry, understand process behaviour, correlate suspicious activity, and confirm whether detection rules actually generate alerts.

**Project:** GraySentinel – Day 15  
**Focus:** EDR, Endpoint Threat Hunting and SIEM Detection  
**Status:** Lab workflow completed; additional telemetry and alert validation recommended.
