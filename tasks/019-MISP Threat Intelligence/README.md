GraySentinel — Day 19: MISP Threat Intelligence Platform
Participant ID: GS-STU-DSOU-2026-098A
Lab: MISP Threat Intelligence Platform
Submission date: 13 December 2026
Validation status: Partially validated
1. Overview
This lab explores a threat-intelligence workflow using:
- MISP — central platform for storing and sharing indicators of compromise (IOCs).
- PyMISP — Python library used to interact with the MISP API.
- Cortex — analyzer framework intended to enrich observables.
- TheHive — incident-response case management platform.
- Docker / Docker Compose — container deployment.
The intended workflow is:

IOC → MISP Event → Cortex Enrichment → TheHive Case → STIX/CSV/JSON Export → Package & Share
Evidence note: This README distinguishes the intended workflow from what the supplied transcript actually demonstrates. Empty API results and missing verification outputs mean the full pipeline must not be described as successfully completed.

2. Objectives
1. Deploy MISP and its supporting containers.
2. Exercise the MISP REST API.
3. Attempt IOC/event creation using PyMISP.
4. Attempt IOC enrichment using Cortex.
5. Attempt case creation in TheHive.
6. Request STIX, CSV, and JSON exports and package the resulting artifacts.
3. Lab Environment
Component	Details shown in transcript
Operating system	Kali Linux
Docker	24.0.7-1
Docker Compose	2.23.0-1
PyMISP	2.5.0
MISP	Docker deployment from MISP/misp-docker
Cortex	Container; port 9001
TheHive	Container; port 9000
MISP API	Port 8080


The transcript uses placeholder hostnames and API keys. Replace them with values from your own isolated lab. Never commit real credentials.
4. Workflow and Commands
Phase 1 — Deploy MISP
sudo apt update
sudo apt install docker.io docker-compose -y
git clone https://github.com/MISP/misp-docker.git
cd misp-docker
cp template.env .env
nano .env
docker compose pull
docker compose up -d
Purpose: Prepare Docker, configure MISP environment variables, pull required images, and start the containers.

Observed: The transcript reports MISP and web containers as started. It does not include a health check or successful browser login.
Phase 2 — Test the MISP API
curl -X POST http://your-server-ip:8080/attributes/restSearch   -H "Authorization: YOUR_API_KEY"   -H "Accept: application/json"   -H "Content-Type: application/json"   -d '{"returnFormat":"json","limit":1}'
Purpose: Send a REST API request to search MISP attributes.

Observed: The response was:
{"response": {"Attribute": []}}
This shows an empty attribute result. It does not prove that IOC data exists in the event store.
Phase 3 — Attempt IOC creation with PyMISP
pip3 install pymisp
The supplied script defines a MISP event named GraySentinel RAT Campaign - IOCs and includes this example indicator:
Type	Value	Comment
ip-dst	45.33.22.11	C2 Server


The script calls misp.add_event() and then attempts to publish the returned event.

Observed: The transcript shows the script source echoed after execution, not the expected success message or a returned event ID. Event creation/publication is therefore not demonstrated by the available output.
Phase 4 — Attempt enrichment with Cortex
The transcript clones and builds the Cortex repository, runs a container on port 9001, and prepares a Python request using analyzer ID VirusTotal_GetReport_1_0.

The displayed result contains:
- detected: true
- malicious: true
- malware_family: RAT
- threat_score: 85
Observed: This is an enrichment-shaped JSON output in the transcript. No analyzer job ID, job completion status, or original provider report is included. Treat the result as simulated/unverified, not confirmed VirusTotal intelligence.
Phase 5 — Attempt TheHive case creation
The transcript starts TheHive on port 9000 and submits a case-creation script referencing MISP event 1.

Displayed response:
{
  "id": "case_12345",
  "title": "Incident from MISP Event 1",
  "severity": 3,
  "status": "New"
}
Observed: A case-shaped response is shown. The script does not retrieve MISP event attributes or attach Cortex enrichment, and the case is not subsequently fetched to confirm persistence or linkage.
Phase 6 — Export and package
The transcript requests three formats:
- iocs.stix
- iocs.csv
- iocs.json
Each displayed API response contains an empty Attribute array.

It then creates a Markdown summary, attempts to package files, prints a SHA256 value, and runs an email command.

Observed limitations:
- Populated STIX/CSV/JSON exports are not demonstrated.
- The archive listing/hash is shown, but archive contents are not independently inspected.
- The email command sends a text message and does not include an attachment argument. Attachment delivery is not demonstrated.
5. Results Summary
Test	Result	Status
MISP container startup	Started messages shown	Partially evidenced
MISP API request	Empty attribute array returned	Request shown; IOC data absent
PyMISP event creation	No success message/event ID shown	Not demonstrated
Cortex enrichment	Malicious/RAT-style JSON shown	Simulated/unverified
TheHive case	Case-shaped JSON shown	Persistence/linkage unverified
STIX/CSV/JSON export	Empty attribute arrays	Populated export not demonstrated
Archive and email	Tar/hash/mail messages shown	Contents and attachment unverified


6. Key Learning Outcomes
- Understand the role of MISP as a central threat-intelligence platform.
- Understand how PyMISP can automate event and attribute operations.
- Understand how Cortex analyzers can enrich observables.
- Understand how TheHive supports incident case management.
- Understand the purpose of exporting and packaging intelligence.
- Learn why API responses, event IDs, analyzer jobs, case retrieval, and file inspection are necessary evidence.
7. Security Recommendations
1. Do not hardcode API keys or passwords in scripts or GitHub repositories.
2. Use HTTPS and certificate validation. The example uses ssl=False; this is not suitable outside a disposable lab.
3. Verify Docker container health, application readiness, and successful UI/API access.
4. After adding an event, record its real event ID and retrieve it to confirm the IOC count.
5. Capture Cortex analyzer job IDs, status, timestamps, and raw reports.
6. Retrieve the TheHive case and verify that the expected observables and enrichment are attached.
7. Re-run exports only after confirming that the MISP event contains attributes.
8. Inspect archive contents and verify the SHA256 checksum.
9. Attach the archive explicitly when sending email, then verify receipt.
8. Validation Statement
Overall status: Partially validated.

The transcript demonstrates setup actions and several integration attempts. It does not prove a complete end-to-end pipeline with populated IOC data. In particular, MISP searches returned no attributes, PyMISP event creation was not confirmed, Cortex output lacks analyzer provenance, TheHive linkage was not verified, and populated exports/attachment delivery were not demonstrated.
9. References
- MISP Docker: https://github.com/MISP/misp-docker
- PyMISP: https://github.com/MISP/PyMISP
- Cortex: https://github.com/TheHive-Project/Cortex
- TheHive: https://github.com/TheHive-Project/TheHive
- NIST SP 800-115: https://csrc.nist.gov/pubs/sp/800/115/final
- DSOU Standard PoC Format v1.0 — supplied lab submission standard.
