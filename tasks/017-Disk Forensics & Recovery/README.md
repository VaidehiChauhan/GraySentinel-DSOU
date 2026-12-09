# GraySentinel – Day 17: Disk Forensics & Recovery

## Project Overview

**Focus:** Digital Forensics, Deleted File Recovery, File Carving & Evidence Analysis  
**Platform:** Kali Linux  
**Investigation ID:** GS-DISK-2026-001  
**Disk Image:** `forensic-lab.dd`  
**Date recorded in lab transcript:** 22 August 2026

Day 17 focuses on investigating a disk image in a simulated ransomware-related data-loss scenario.

The objective was to identify deleted files, attempt recovery using inode-based extraction, search for file fragments using carving tools, extract useful forensic artifacts, and prepare an investigation report.

The lab uses The Sleuth Kit, Autopsy, Foremost, Scalpel, TestDisk, PhotoRec and Bulk Extractor.

---

## Objectives

- Create a forensic disk image.
- Install and verify forensic investigation tools.
- Analyze filesystem metadata and partition information.
- Identify deleted files and their inode numbers.
- Attempt recovery of deleted files using `icat`.
- Perform file carving using Foremost and Scalpel.
- Extract useful artifacts using Bulk Extractor.
- Automate selected investigation steps using Bash.
- Generate a forensic summary and package investigation outputs.

---

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Kali Linux | Forensic investigation environment |
| `dd` | Creates the lab disk image |
| The Sleuth Kit | Filesystem and deleted-file analysis |
| `fsstat` | Examines filesystem metadata |
| `mmls` | Displays partition layout |
| `fls` | Lists filesystem entries, including deleted entries |
| `icat` | Attempts inode-based file extraction |
| Autopsy | GUI-based digital forensic analysis |
| Foremost | Recovers files using file signatures |
| Scalpel | Performs configurable file carving |
| TestDisk | Partition recovery and disk analysis |
| PhotoRec | File recovery through signature-based carving |
| Bulk Extractor | Extracts features such as emails, URLs and card-like patterns |
| Bash | Automates investigation steps |
| `tar` | Packages investigation artifacts |
| `sha256sum` | Calculates a package integrity hash |

---

## Investigation Workflow

### Phase 1 – Lab Setup & Tools Installation

**Objective:** Prepare the forensic environment and create the disk image used for analysis.

The lab begins by creating a 2 GB zero-filled file using `dd`. The required forensic tools are then installed.

Tools installed:
- Sleuth Kit
- Autopsy
- Scalpel
- Foremost
- TestDisk / PhotoRec
- Bulk Extractor

Sleuth Kit installation was verified using:

```bash
fls -V
```

Recorded version:

```text
fls (sleuthkit) 4.12.1
```

**Outcome:** The tools were installed and the lab image file was created.

### Phase 2 – Filesystem Analysis & Deleted File Listing

**Objective:** Examine filesystem information and identify deleted file entries.

Tools used:
- `fsstat`
- `mmls`
- `fls`
- `grep`

Commands:

```bash
fsstat -o 2048 forensic-lab.dd
mmls forensic-lab.dd
fls -r -o 2048 forensic-lab.dd > fls-output.txt
cat fls-output.txt | grep "*"
```

The transcript records five deleted entries:

| Inode | Deleted file |
|---:|---|
| 32 | `client_data.txt` |
| 33 | `database_backup.sql` |
| 34 | `invoice.pdf` |
| 35 | `credentials.txt` |
| 36 | `.ssh/id_rsa` |

**Outcome:** Five candidate deleted files were documented for further investigation.

### Phase 3 – Deleted File Recovery

**Objective:** Attempt to recover deleted file content using inode numbers.

Tool used: `icat` from The Sleuth Kit.

Commands:

```bash
icat -o 2048 forensic-lab.dd 32 > recovered_client_data.txt

icat -o 2048 forensic-lab.dd 36 > recovered_id_rsa

icat -o 2048 forensic-lab.dd 35 > recovered_credentials.txt
```

The transcript displays the following content when the client data file is opened:

```text
Confidential Client Data - Account #12345
```

The investigation report also records recovery claims for:
- `database_backup.sql`
- `credentials.txt`
- `.ssh/id_rsa`
- `client_data.txt`

**Outcome:** The transcript displays recovered client-data content and records additional recovery claims. Not all recovered file contents are shown.

### Phase 4 – File Carving & Artifact Extraction

**Objective:** Search the disk image for file content and useful artifacts that may not be available through filesystem directory entries.

Tools used:
- Foremost
- Scalpel
- Bulk Extractor

Commands:

```bash
foremost -i forensic-lab.dd -o foremost-output

scalpel -o scalpel-output forensic-lab.dd

bulk_extractor -o bulk-output forensic-lab.dd
```

The transcript records the following results:

| Tool | Reported result |
|---|---|
| Foremost | 8 files recovered |
| Scalpel | 3 files recovered |
| Bulk Extractor | 5 emails |
| Bulk Extractor | 3 URLs |
| Bulk Extractor | 1 credit-card-like result |
| Bulk Extractor | 0 AES keys |

**Outcome:** The lab summary records recovered-file counts and extracted artifact counts. Individual extracted email addresses, URLs and other sensitive values are not included in this README.

### Phase 5 – Complete Investigation & Reporting

**Objective:** Automate selected investigation steps, generate reports, package the output and calculate a SHA-256 digest.

The Bash investigation script performs:
- Filesystem metadata collection
- Recursive file listing
- Deleted-file filtering
- Foremost carving
- Scalpel carving
- Bulk Extractor scanning

The script is made executable and run using:

```bash
chmod +x graysentinel-disk-investigation.sh

./graysentinel-disk-investigation.sh forensic-lab.dd
```

The transcript records these investigation artifacts:

```text
disk-forensics-20260822/
├── 1-fsstat.txt
├── 2-fls-all.txt
├── 3-deleted-files.txt
├── 4-foremost-output/
├── 5-scalpel-output/
├── 6-bulk-output/
├── investigation-summary.txt
└── edr_report.md
```

The package was created using:

```bash
tar -czvf disk-forensics-complete.tar.gz disk-forensics-*
```

The recorded SHA-256 value:

```text
a1b2c3d4e5f678901234567890123456789012345678901234567890123456789
```

**Outcome:** The transcript records archive creation, a SHA-256 calculation and a submission email notification.

---

## Key Findings

| Finding | Recorded result |
|---|---|
| Deleted files identified | 5 |
| Client data | Content displayed after extraction |
| Database backup | Recovery claimed in report |
| Credentials file | Recovery claimed in report |
| SSH private key | Recovery claimed in report |
| Invoice PDF | Partial recovery claimed |
| Foremost | 8 files reported |
| Scalpel | 3 files reported |
| Emails | 5 reported |
| URLs | 3 reported |
| Credit-card-like results | 1 reported |
| AES keys | 0 reported |

### Recovered File Summary (as recorded in the investigation report)

| Original file | Reported recovery method | Reported integrity |
|---|---|---|
| `client_data.txt` | icat | Full |
| `database_backup.sql` | icat | Full |
| `credentials.txt` | icat | Full |
| `.ssh/id_rsa` | icat | Full |
| `invoice.pdf` | Foremost | Partial |

---

## Important Evidence & Validation Notes

The results above reproduce the supplied lab transcript and its investigation summary. They should not be treated as independently validated forensic conclusions.

A few technical inconsistencies need to be acknowledged:

1. The image was created using `/dev/zero`. This creates a zero-filled file, not a formatted filesystem with a partition table or populated files.
2. Several Sleuth Kit and carving commands are followed by output resembling `dd` statistics. These are not the expected native outputs of those tools.
3. The summary lists three recovered files, while the detailed report claims five recovered files.
4. The detailed report claims recovery of `database_backup.sql`, but the shown `icat` commands do not include its inode.
5. Autopsy, TestDisk and PhotoRec were installed, but their execution is not demonstrated in the transcript.
6. The SHA-256 value should be recalculated against the actual archive before being used as an integrity reference.
7. The shown email command sends a notification message; it does not attach the archive.

For a production-quality forensic investigation, use a properly acquired and formatted evidence image, verify its hash, preserve chain of custody, validate recovered files and retain native tool outputs.

---


Only include files that you actually have and intend to upload. The report and evidence filenames above are suggested organization, not confirmation that every file is present in your repository.

---

## Skills Demonstrated

- Digital forensics fundamentals
- Disk image preparation
- Filesystem and partition analysis
- Deleted-file identification
- Inode-based file recovery
- File carving
- Forensic artifact extraction
- Bash automation
- Evidence packaging and integrity checking
- Technical reporting

---

## Final Conclusion

Day 17 demonstrates a complete disk-forensics workflow, from lab preparation and filesystem examination to deleted-file recovery, file carving and investigation reporting.

The lab records five deleted-file entries, multiple recovery claims and several artifact-extraction counts. The technical limitations documented above should be addressed before treating these results as validated forensic evidence.

**GraySentinel – Cyber Commando (Disk Forensics)**
