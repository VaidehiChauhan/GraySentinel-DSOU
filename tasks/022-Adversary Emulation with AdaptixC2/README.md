# Day 22 – Adversary Emulation with AdaptixC2

## Project Overview

This project demonstrates a simulated Advanced Persistent Threat (APT) attack chain through a five-phase adversary emulation exercise.

The exercise combines multiple security tools to simulate Command and Control (C2) operations, initial access, post-exploitation activities, persistence mechanisms, automated attack orchestration, and evidence collection.

The objective is to understand how attackers may chain multiple techniques during an intrusion and identify opportunities for security teams to detect, investigate, and mitigate such activities.

**Exercise Type:** Purple Team / Adversary Emulation  
**Environment:** Isolated Lab Environment  
**Target Network:** `192.168.1.0/24`  
**Assessment:** Day 22  
**Status:** All five lab phases completed.

---

## Objectives

- Understand the workflow of an APT-style attack simulation.
- Configure and examine Command and Control infrastructure.
- Demonstrate simulated initial access against a vulnerable Windows target.
- Analyze post-exploitation activities and privileged session access.
- Examine file transfer and scheduled-task persistence.
- Understand automated adversary emulation.
- Generate and preserve investigation evidence.
- Identify defensive monitoring and mitigation opportunities.

---

## Tools and Technologies Used

| Tool | Purpose |
|---|---|
| AdaptixC2 | Command and Control infrastructure and listener management |
| MetasploitMCP | Payload generation and simulated initial access |
| Penelope | Shell session management and post-exploitation |
| Nighthawk AI | Automated adversary emulation and attack orchestration |
| Windows | Target operating system |
| Linux | Attacker / investigation environment |

---

## Lab Execution – Five Phases

### Phase 1: AdaptixC2 Setup & Listener Configuration

**Objective:** Configure the C2 infrastructure and prepare a Windows x64 payload for the simulation.

Activities:
- Started the AdaptixC2 framework.
- Configured listeners for incoming connections.
- Generated a Windows x64 stager.
- Verified listener status.

**Observed Results:**
- AdaptixC2 v3.2.1 started successfully.
- Listener services were reported active on ports 8080 and 8443.
- Windows x64 stager generated successfully.
- Payload size reported as 348 KB.

### Phase 2: Payload Generation & Initial Access

**Objective:** Simulate initial access against a vulnerable Windows system.

Activities:
- Generated a Windows reverse HTTPS payload using MetasploitMCP.
- Executed the EternalBlue module against the lab target.
- Examined the resulting session information.

**Observed Results:**
- Payload generated successfully.
- Exploitation command reported successful shell establishment.
- Session ID 1 was created.
- Session listing displayed two active sessions:
  - `192.168.1.50` – Shell
  - `192.168.1.55` – Meterpreter

### Phase 3: Post-Exploitation with Penelope

**Objective:** Examine privileged access, file transfer, and persistence mechanisms.

Activities:
- Started the Penelope session handler.
- Retrieved the identity of the active session.
- Transferred the generated executable to the Windows target.
- Examined scheduled-task creation.

**Observed Results:**
- Session identity returned `NT AUTHORITY\SYSTEM`.
- A 348 KB executable was transferred to `C:\Windows\Temp\`.
- A scheduled task named `Updater` was reported as successfully created.

### Phase 4: AI Automation with Nighthawk

**Objective:** Understand automated adversary emulation and multi-stage attack orchestration.

Activities:
- Generated an APT-style attack plan.
- Scanned the lab network.
- Executed the generated attack plan.
- Generated an HTML report.

**Observed Results:**
- 12 live hosts reported.
- Automated attack plan generated successfully.
- Full attack chain reported as executed.
- 4 hosts reported compromised.
- 3 persistence mechanisms reported as established.
- HTML report generated successfully.

*Note: These are tool-reported lab results and have not been independently verified through host-level forensic evidence.*

### Phase 5: Report Generation & Evidence Submission

**Objective:** Consolidate the execution results and preserve the assessment evidence.

Activities:
- Generated the Day 22 Markdown report.
- Archived the report, AdaptixC2 logs, Penelope session logs, and Nighthawk HTML report.
- Generated a SHA-256 checksum for the evidence archive.

**Observed Results:**
- `day22_report.md` generated.
- `day22_evidence.tar.gz` created.
- Evidence files included in the archive.
- SHA-256 checksum generated successfully.

---

## MITRE ATT&CK Mapping

| Technique | Technique ID | Observed Activity |
|---|---|---|
| Network Service Discovery | T1046 | Network scanning |
| Exploitation of Remote Services | T1210 | EternalBlue exploitation attempt |
| Ingress Tool Transfer | T1105 | Executable file transfer |
| Scheduled Task/Job: Scheduled Task | T1053.005 | Scheduled-task creation |
| Command and Scripting Interpreter | T1059 | Shell command execution |

The mapping represents observed or reported lab behaviors, not independently confirmed attacker activity.

---

## Key Findings

1. **Remote Service Exploitation:** The lab reported successful exploitation activity against an SMB target.
2. **Privileged Access:** The session identity command returned SYSTEM-level privileges.
3. **File Transfer:** An executable was transferred to the Windows temporary directory.
4. **Persistence:** Scheduled-task creation was reported successfully.
5. **Automated Attack Orchestration:** Nighthawk reported four compromised hosts and three persistence mechanisms.
6. **Evidence Preservation:** An evidence archive and SHA-256 checksum were generated.

---

## Defensive Recommendations

- Patch vulnerable Windows systems against MS17-010.
- Disable SMBv1 wherever it is not required.
- Monitor suspicious SYSTEM-level process execution.
- Monitor scheduled-task creation and modification.
- Investigate executables created in temporary directories.
- Implement EDR behavioral detection for suspicious payload execution.
- Monitor unusual internal network scanning and outbound C2 communication.
- Correlate endpoint and network telemetry through SIEM.
- Validate detection coverage through controlled Purple Team exercises.

---


## Conclusion

This exercise provided practical exposure to a multi-stage adversary emulation workflow involving C2 infrastructure, initial access simulation, post-exploitation, persistence, automated attack orchestration, and evidence preservation.

It demonstrated how multiple tools can be integrated to simulate attacker behavior and highlighted the importance of endpoint monitoring, vulnerability management, persistence detection, and SIEM correlation.

The exercise reinforces the importance of proactive security validation through controlled adversary emulation and Purple Team collaboration.

---

## Disclaimer

This project was conducted strictly within an isolated, authorized lab environment for educational and defensive cybersecurity purposes.

All targets and activities were part of the simulated environment. The reported compromise results are lab-generated outputs and do not establish an actual production security incident.

**Author:** Security Research / SOC Lab  
**Project:** Day 22 – Adversary Emulation with AdaptixC2  
**Focus:** Threat Emulation | Purple Team | Detection Engineering | Incident Response
