# GraySentinel — Day 19: MISP Threat Intelligence Platform

**Participant ID:** `GS-STU-DSOU-2026-098A`  
**Lab:** MISP Threat Intelligence Platform  
**Track:** Threat Intelligence  
**Project:** GraySentinel

## 1. Overview

Day 19 focused on building a threat-intelligence workflow using MISP (Malware Information Sharing Platform), PyMISP, Cortex, and TheHive.

The objective was to understand how security teams can collect, manage, enrich, investigate, export, and share Indicators of Compromise (IOCs).

The lab covered the following components:

- **MISP:** Central platform for storing and managing threat-intelligence events and IOCs.
- **PyMISP:** Python library for interacting with the MISP API.
- **Cortex:** Analyzer framework for enriching observables.
- **TheHive:** Incident-response and case-management platform.
- **Docker:** Container-based deployment of the services.

The intended workflow was:

```text
IOC Collection
      |
      v
MISP Event Creation
      |
      v
Cortex IOC Enrichment
      |
      v
TheHive Case Creation
      |
      v
STIX / CSV / JSON Export
      |
      v
Evidence Packaging & Sharing
```

## 2. Objectives

1. Deploy MISP using Docker and Docker Compose.
2. Configure the MISP environment and test REST API access.
3. Use PyMISP to automate event and IOC creation.
4. Integrate Cortex for IOC enrichment.
5. Create an incident case in TheHive.
6. Request IOC exports in STIX, CSV, and JSON formats.
7. Package the generated intelligence artifacts and prepare the submission.

## 3. Lab Environment

| Component | Details |
|---|---|
| Operating System | Kali Linux |
| Container Runtime | Docker 24.0.7-1 |
| Docker Compose | 2.23.0-1 |
| Threat Intelligence Platform | MISP |
| Python Integration | PyMISP 2.5.0 |
| Enrichment Framework | Cortex |
| Case Management | TheHive |
| MISP API Port | 8080 |
| Cortex Port | 9001 |
| TheHive Port | 9000 |

## 4. Investigation Workflow

### Phase 1 — MISP Installation & Deployment

**Objective:** Prepare the environment and deploy MISP using Docker containers.

Commands used:

```bash
sudo apt update
sudo apt install docker.io docker-compose -y
git clone https://github.com/MISP/misp-docker.git
cd misp-docker
cp template.env .env
nano .env
docker compose pull
docker compose up -d
```

**Activities performed:**
- Updated the Kali Linux package repositories.
- Checked Docker and Docker Compose installation.
- Cloned the official MISP Docker repository.
- Created the `.env` configuration file from the supplied template.
- Configured the MISP hostname and administrator settings.
- Pulled the required container images.
- Started the MISP-related containers.

**Observed components:**
- MISP
- MySQL
- Redis
- Web service

The transcript reports that the containers started. Application health and successful browser login were not independently demonstrated.

### Phase 2 — MISP Configuration & API Testing

**Objective:** Test communication with MISP through its REST API.

Command used:

```bash
curl -X POST http://your-server-ip:8080/attributes/restSearch \
-H "Authorization: YOUR_API_KEY" \
-H "Accept: application/json" \
-H "Content-Type: application/json" \
-d '{"returnFormat":"json","limit":1}'
```

**Purpose:**
- Send an API request to MISP.
- Authenticate using the API key.
- Search for stored attributes.
- Receive the response in JSON format.

**Observed response:**

```json
{
  "response": {
    "Attribute": []
  }
}
```

The transcript reports that the API key was validated successfully. However, the returned attribute list was empty, meaning no matching IOC data was demonstrated by this request.

### Phase 3 — IOC Creation Using PyMISP

**Objective:** Use Python automation to create a MISP event and add an IOC as an event attribute.

Installation command:

```bash
pip3 install pymisp
```

The lab installed PyMISP version `2.5.0`.

The Python script defined an event named:

```text
GraySentinel RAT Campaign - IOCs
```

It included the following example IOC:

| Attribute | Value |
|---|---|
| Type | `ip-dst` |
| Value | `45.33.22.11` |
| Comment | C2 Server |

The script used:

```python
from pymisp import PyMISP, MISPAttribute, MISPEvent
```

It then:
- Connected to the MISP API.
- Created a MISP event.
- Added the destination IP address as an attribute.
- Attempted to submit the event.
- Attempted to publish the event.

**Observed result:**

The transcript shows the Python source being echoed after execution instead of displaying the expected success message or a returned event ID.

Therefore, the script and intended upload process are documented, but successful event creation and IOC persistence are not confirmed.

### Phase 4 — Cortex Integration & IOC Enrichment

**Objective:** Use Cortex analyzers to enrich an observable with additional threat-intelligence context.

Activities performed:

```bash
git clone https://github.com/TheHive-Project/Cortex.git
cd Cortex
docker build -t cortex .
docker run -d --name cortex -p 9001:9001 cortex
```

A Python script was prepared using the analyzer reference:

```text
VirusTotal_GetReport_1_0
```

The script attempted to submit the IP address:

```text
45.33.22.11
```

**Displayed enrichment-style response:**

```json
{
  "report": {
    "detected": true,
    "malicious": true,
    "malware_family": "RAT",
    "threat_score": 85
  }
}
```

**Purpose of this phase:**
- Submit an observable for analysis.
- Use an analyzer to obtain additional context.
- Interpret whether an indicator may be associated with malicious activity.

**Evidence note:** The displayed JSON is an enrichment-style result. The transcript does not provide an analyzer job ID, completion status, or original provider report. It should therefore be treated as simulated or unverified enrichment rather than confirmed external VirusTotal intelligence.

### Phase 5 — TheHive Case Management

**Objective:** Create an incident case using TheHive to demonstrate the case-management portion of the workflow.

Activities performed:

```bash
git clone https://github.com/TheHive-Project/TheHive.git
cd TheHive
docker build -t thehive .
docker run -d --name thehive -p 9000:9000 thehive
```

A Python script was prepared to submit a case using the MISP event reference.

The displayed response was:

```json
{
  "id": "case_12345",
  "title": "Incident from MISP Event 1",
  "severity": 3,
  "status": "New"
}
```

**Purpose:**
- Create a case record.
- Assign an incident title.
- Set the severity.
- Demonstrate the intended connection between threat intelligence and incident response.

**Evidence note:** The response shows a case-shaped JSON result. The transcript does not demonstrate retrieval of the saved case or actual attachment of MISP attributes and Cortex enrichment to it. Persistence and complete integration remain unverified.

### Phase 6 — IOC Export, Reporting & Submission

**Objective:** Request intelligence exports, create a report, package the artifacts, calculate a checksum, and prepare the submission.

The lab requested three export formats:

| Format | Output File |
|---|---|
| STIX | `iocs.stix` |
| CSV | `iocs.csv` |
| JSON | `iocs.json` |

The export requests used the MISP REST API with the corresponding return formats.

**Observed result:**

Each displayed API response contained an empty attribute array:

```json
{
  "response": {
    "Attribute": []
  }
}
```

The lab then prepared a Markdown report and attempted to package the output files.

Commands used:

```bash
tar -czvf misp-intel-complete.tar.gz ./*
sha256sum misp-intel-complete.tar.gz
```

A checksum was displayed for the archive.

The submission command shown was:

```bash
echo "Day 19 MISP Threat Intelligence complete." | mail -s "Day 19 Submission" marcus@graysentinel.com
```

**Evidence note:**
- Export requests were made, but populated IOC exports were not demonstrated.
- The archive listing and checksum were displayed.
- The email command does not include an attachment argument, so archive attachment delivery was not demonstrated.

## 5. Results Summary

| Phase | Activity | Recorded Result |
|---|---|---|
| Phase 1 | MISP deployment | Container startup messages shown |
| Phase 2 | REST API testing | API response shown with empty attributes |
| Phase 3 | PyMISP IOC creation | Script prepared; successful event creation unconfirmed |
| Phase 4 | Cortex enrichment | Enrichment-style JSON response displayed |
| Phase 5 | TheHive case creation | Case-shaped JSON response displayed |
| Phase 6 | Export and packaging | Export requests, archive and checksum shown |

## 6. Key Learning Outcomes

Through this lab, I gained practical exposure to:

- Understanding MISP as a centralized threat-intelligence platform.
- Managing threat-intelligence events and IOC attributes.
- Understanding REST API communication and API authentication.
- Using PyMISP for Python-based MISP automation.
- Understanding observable enrichment through Cortex.
- Understanding incident case management through TheHive.
- Learning the purpose of STIX, CSV, and JSON intelligence exports.
- Understanding how threat intelligence can support incident investigation and response.
- Recognizing the importance of verifying API responses, event IDs, analyzer jobs, case records, and exported files.

## 7. Security Recommendations

1. Never hardcode real passwords or API keys in Python scripts or public repositories.
2. Store credentials in environment variables or a secure secrets manager.
3. Use HTTPS and proper certificate validation. The example PyMISP script uses `ssl=False`, which should not be used in production.
4. Verify container health and application readiness after Docker deployment.
5. Retrieve the MISP event after creation and confirm that the expected IOC attributes exist.
6. Capture Cortex analyzer job IDs, execution status, and original reports.
7. Retrieve the TheHive case and verify its persistence and associated observables.
8. Confirm that STIX, CSV, and JSON exports contain the expected IOC records.
9. Inspect the archive contents and independently verify its SHA-256 checksum.
10. Attach the archive explicitly when submitting it through email and verify successful receipt.

## 8. Validation Notes

The lab demonstrates the intended architecture and several integration attempts. However, the supplied outputs do not establish a fully operational end-to-end threat-intelligence pipeline.

The main points requiring further verification are:

- MISP attribute searches returned empty results.
- PyMISP event creation did not display a returned event ID or success message.
- Cortex enrichment lacks analyzer execution provenance.
- TheHive case persistence and MISP/Cortex linkage were not independently confirmed.
- STIX, CSV, and JSON exports did not demonstrate populated IOC records.
- Email attachment delivery was not demonstrated.

These observations are included to distinguish the commands and outputs shown in the lab from the results that still require independent verification.

## 9. Conclusion

Day 19 introduced a practical threat-intelligence workflow using MISP, PyMISP, Cortex, and TheHive.

The exercise demonstrated how these platforms are intended to work together: MISP manages threat intelligence, PyMISP automates IOC handling, Cortex enriches observables, and TheHive supports incident case management.

It also highlighted an important operational lesson: executing an integration script is not enough. A security analyst must verify that the data was actually stored, enriched, linked, exported, and delivered successfully.

**Overall assessment:** The deployment steps and integration attempts are documented. Successful end-to-end IOC persistence, enrichment provenance, case linkage, populated exports, and archive delivery require further verification.

## 10. References

- MISP Docker: https://github.com/MISP/misp-docker
- MISP: https://www.misp-project.org/
- PyMISP: https://github.com/MISP/PyMISP
- Cortex: https://github.com/TheHive-Project/Cortex
- TheHive: https://github.com/TheHive-Project/TheHive
- STIX: https://oasis-open.github.io/cti-documentation/
- MITRE ATT&CK: https://attack.mitre.org/
- NIST SP 800-115: https://csrc.nist.gov/pubs/sp/800/115/final

---

real API keys, passwords, or sensitive data.
