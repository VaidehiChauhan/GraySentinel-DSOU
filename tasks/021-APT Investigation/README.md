# GrayOS – Day 21: APT Investigation Capstone

## Advanced Persistent Threat (APT) Investigation | Week 3 Capstone

**Project:** GrayOS – Blue Team / Digital Forensics & Incident Response (DFIR)  
**Investigation Case:** `APT-2026-09-03-001`  
**TheHive Case ID:** `12345`  
**Environment:** Linux-based investigation lab  
**Focus:** APT Investigation, Memory Forensics, Malware Detection, Threat Intelligence, Network Analysis and Incident Response.

---

## 1. Project Overview

This lab exercise demonstrates an end-to-end Advanced Persistent Threat (APT) investigation workflow using multiple cybersecurity tools.

The objective was to investigate simulated suspicious activities across endpoint, memory, file and network evidence, correlate Indicators of Compromise (IOCs), reconstruct the possible attack timeline, manage the investigation case and preserve forensic evidence.

The investigation involved importing EDR alerts into TheHive, analyzing a memory dump using Volatility, scanning evidence files with YARA, enriching threat intelligence through MISP, identifying suspicious network beaconing using RITA and visualizing investigation events through Elasticsearch.

The exercise concluded with investigation report generation, evidence archiving and SHA-256 checksum generation.

## 2. Objectives

- Import and investigate endpoint detection alerts.
- Identify suspicious processes and potential memory injection.
- Detect malware-related patterns using YARA rules.
- Retrieve and correlate threat intelligence indicators.
- Identify potential Command and Control (C2) beaconing.
- Build an investigation dashboard and event timeline.
- Manage investigation progress and follow-up tasks.
- Generate an APT investigation report.
- Preserve evidence and verify archive integrity.

## 3. Tools and Technologies Used

| Tool | Purpose |
|---|---|
| TheHive | Incident and investigation case management |
| Volatility 2.6.1 | Memory forensics and process analysis |
| YARA 4.2.0 | Malware pattern detection |
| MISP 2.4.171 | Threat intelligence collection and IOC enrichment |
| RITA | Network beaconing detection and analysis |
| Elasticsearch 8.6.0 | Investigation dashboard and event visualization |
| Shell-GPT | AI-assisted investigation report generation |
| TAR | Evidence archiving and compression |
| SHA-256 | Evidence integrity verification |

## 4. Investigation Workflow

### Phase 1: EDR Alert Import and Case Creation

**Command:**
```bash
thehive import alert --file edr_alerts.json
```

**Objective:**
Import endpoint detection alerts into TheHive and create a centralized investigation case.

**Results:**
- 47 EDR alerts imported.
- 17 observables associated with the case.
- Investigation case created: `APT-2026-09-03-001`.
- Case ID: `12345`.

### Phase 2: Memory Forensics Using Volatility

**Identify memory image information:**
```bash
volatility -f memory.dmp imageinfo
```

**List running processes:**
```bash
volatility -f memory.dmp --profile=Win10x64_19041 pslist
```

**Identify suspicious memory regions:**
```bash
volatility -f memory.dmp --profile=Win10x64_19041 malfind
```

**Findings:**
- Identified possible Windows memory profiles.
- Detected `suspicious.exe` with PID `5678`.
- Volatility reported a suspicious memory region containing an MZ header and PE image.

**Security significance:**

The finding is consistent with possible process injection and requires further forensic validation.

### Phase 3: Malware Detection Using YARA

**Command:**
```bash
yara -r apt_rules.yar /mnt/evidence/
```

**Findings:**

| YARA Rule | Matched File |
|---|---|
| APT_Backdoor | sample.exe |
| APT_Persistence | registry.bin |

Two YARA rule matches were reported.

**Security significance:**

The matches identify files requiring further malware analysis and investigation of possible persistence mechanisms.

### Phase 4: Threat Intelligence Enrichment Using MISP

**Fetch threat intelligence:**
```bash
misp fetch --org APT_Group --type indicators
```

**Enrich investigation case:**
```bash
misp enrich --case APT-2026-09-03-001
```

**Results:**

| Indicator Type | Quantity |
|---|---:|
| IP Addresses | 8 |
| Domains | 5 |
| File Hashes | 10 |
| Total Indicators | 23 |

Three additional IOCs were added to the investigation case.

**Security significance:**

Threat intelligence enrichment provides external context for investigating suspicious IP addresses, domains and file hashes.

### Phase 5: C2 Beaconing Detection Using RITA

**Command:**
```bash
rita show-beacons --db APT_Analysis
```

**Findings:**

| Internal Source | External Destination | Score | Connections | Interval |
|---|---|---:|---:|---|
| 192.168.1.105 | 45.33.22.11:443 | 0.99 | 2841 | 9.2 ± 1.1 sec |
| 192.168.1.115 | 203.0.113.5:53 | 0.97 | 1822 | 13.1 ± 2.3 sec |

**Security significance:**

Two highly regular communication patterns were identified.

Such repeated communication may indicate automated beaconing associated with Command and Control activity.

Further endpoint and network correlation is required before confirming malicious communication.

### Phase 6: Investigation Dashboard and Timeline

**Create dashboard:**
```bash
elastic create-dashboard --template apt_dashboard.json
```

**Insert investigation events:**
```bash
elastic insert-timeline --case APT-2026-09-03-001
```

**Results:**
- Dashboard created: `APT Investigation`.
- Visualizations: Timeline, Top IOCs and Alert Severity.
- 12 events added to the timeline.
- Timeline reported 47 events spanning 08:00 to 17:30 on 2026-09-03.

**Security significance:**

Centralized visualization helps investigators correlate security events and understand the possible sequence of attacker activities.

### Phase 7: TheHive Case Management

**Update case status:**
```bash
thehive case update APT-2026-09-03-001 --status InProgress
```

**Create investigation task:**
```bash
thehive task add --case APT-2026-09-03-001 --title "Analyze C2 traffic"
```

**Results:**
- Investigation status updated to `InProgress`.
- Follow-up task created: `Analyze C2 traffic`.

### Phase 8: Investigation Report Generation

**Command:**
```bash
shell-gpt "Write APT investigation report"
```

The generated report included:

- Executive Summary
- Incident Timeline
- Indicators of Compromise
- Investigation Findings
- Security Recommendations

The report identified suspected phishing, payload execution, persistence and C2 communication in its narrative. These attack-chain details require corroboration with original forensic artifacts.

### Phase 9: Evidence Archiving and Integrity Verification

**Create compressed evidence archive:**
```bash
tar -czvf apt_evidence.tar.gz apt_evidence/
```

**Generate SHA-256 checksum:**
```bash
sha256sum apt_evidence.tar.gz
```

**Evidence files included:**

```text
apt_evidence/
├── edr_alerts.json
├── memory.dmp
├── yara_matches.txt
├── rita_beacons.csv
└── report.md
```

**Objective:**

Preserve the collected investigation artifacts in a single compressed archive and generate a cryptographic checksum to support evidence integrity verification.

---

## 5. Key Investigation Findings

| ID | Finding | Observation |
|---|---|---|
| F-01 | Suspicious Process | suspicious.exe identified with PID 5678 |
| F-02 | Possible Process Injection | MZ/PE header reported in suspicious memory region |
| F-03 | Malware Detection | Two YARA rule matches |
| F-04 | Threat Intelligence | 23 indicators fetched and 3 new IOCs added |
| F-05 | Potential C2 Beaconing | Two high-scoring periodic communication patterns |
| F-06 | Investigation Timeline | 47 events reported |
| F-07 | Evidence Preservation | Archive created and SHA-256 command executed |

## 6. MITRE ATT&CK Mapping

The following mappings represent the suspected behaviors described or observed during the exercise.

| Technique | MITRE ID | Description |
|---|---|---|
| Phishing | T1566 | Initial access, as described in generated report |
| Malicious File | T1204.002 | Execution of a malicious file, as described in generated report |
| Process Injection | T1055 | Suspicious memory injection indicator |
| Scheduled Task | T1053.005 | Persistence, as described in generated report |
| Application Layer Protocol | T1071 | Candidate C2 communication technique |

**Note:** Some mappings are based on the generated report narrative rather than independently verified forensic artifacts. They should be treated as provisional.

## 7. Recommended Security Actions

1. Investigate the suspicious process and validate the reported memory injection.
2. Analyze YARA matches and verify the complete file hashes.
3. Correlate suspicious network connections with endpoint, DNS, proxy and firewall logs.
4. Validate external destinations and threat intelligence before applying blocks.
5. Investigate possible persistence mechanisms using Windows event logs and scheduled-task artifacts.
6. Isolate confirmed compromised systems through approved incident-response procedures.
7. Improve EDR detection rules for process injection and suspicious beaconing behavior.
8. Maintain proper evidence custody and integrity records.

## 8. Investigation Summary

| Metric | Result |
|---|---:|
| EDR Alerts Imported | 47 |
| Case Observables | 17 |
| Threat Intelligence Indicators Fetched | 23 |
| YARA Rule Matches | 2 |
| New IOCs Added | 3 |
| Potential Beaconing Patterns | 2 |
| Timeline Events Reported | 47 |
| Investigation Tasks Created | 1 |

## 9. Conclusion

The GrayOS Day 21 capstone demonstrated a multi-tool APT investigation workflow covering endpoint alert management, memory forensics, malware pattern detection, threat intelligence enrichment, network beaconing analysis, event visualization and forensic evidence preservation.

The exercise highlighted the importance of correlating multiple security data sources rather than relying on a single detection tool.

The investigation workflow was demonstrated successfully. However, the supplied lab outputs do not independently establish a real-world compromise, complete attack reconstruction or successful incident containment. Further forensic validation and containment verification would be required before closing an actual security incident.


---

## 11. Key Learnings

- Understanding end-to-end APT investigation workflows.
- Performing memory forensics and suspicious process identification.
- Applying YARA rules for malware detection.
- Using MISP for threat intelligence enrichment.
- Identifying potential C2 beaconing patterns using RITA.
- Building investigation dashboards and event timelines.
- Managing security incidents through TheHive.
- Understanding evidence preservation and SHA-256 integrity verification.
- Correlating technical findings with MITRE ATT&CK.

---

**Project:** GrayOS – Day 21 APT Investigation Capstone  
**Domain:** Cybersecurity | Blue Team | DFIR | Threat Hunting | Incident Response

**Disclaimer:** This documentation describes a simulated laboratory exercise and its displayed outputs. It does not represent a confirmed compromise of a production environment.
