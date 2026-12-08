# GraySentinel – Day 16: Memory Forensics with Volatility 3

## Project Overview

Day 16 focuses on practical Windows memory forensics using **Volatility 3**. The objective is to investigate five simulated security incidents by analysing a captured memory image (`memory.dmp`).

Memory forensics helps security analysts investigate suspicious processes, credential-access activity, process injection, hidden processes, ransomware behaviour and possible command-and-control (C2) communication.

This exercise follows a SOC/DFIR investigation approach: identify suspicious activity, examine memory artifacts, collect relevant evidence and document potential security implications.

## Objectives

- Understand how to investigate a Windows memory dump.
- Identify suspicious and hidden processes.
- Investigate possible credential dumping and LSASS access.
- Detect indicators of process injection.
- Investigate possible DKOM-based process hiding.
- Examine possible ransomware activity and persistence.
- Identify suspicious network connections and potential C2 indicators.
- Practise using Volatility 3 plugins during incident response.

## Tools Used

| Tool | Purpose |
|---|---|
| **Volatility 3** | Main memory-forensics framework used to analyse Windows memory dumps. |
| **Python 3 / pip3** | Installs Volatility 3 and its dependencies. |
| **pycryptodome** | Python cryptography dependency used by supporting workflows. |
| **strings** | Extracts readable text from dumped memory, such as URLs, commands and possible indicators. |
| **grep** | Filters output for keywords, process IDs, URLs and suspicious patterns. |
| **cat** | Displays saved investigation output files. |
| **awk** | Extracts selected columns from command output. |
| **sort** | Sorts process ID lists before comparison. |
| **comm** | Compares sorted lists to identify differences, including possible hidden process candidates. |
| **Linux shell utilities** | Redirect and organise command output for later analysis. |

## Incident Investigation

### Incident 1 – Mimikatz Credential Dumping

**Scenario:** A user reports a suspicious PowerShell popup. A memory dump is captured, and investigators suspect that Mimikatz may have been executed to access credentials.

**Investigation objectives:**
- Identify running processes.
- Review PowerShell command-line activity.
- Investigate possible access to LSASS.
- Examine credential-related memory artifacts.
- Review network connections for possible C2 activity.

**Commands and plugins used:**
- `windows.info` – identifies information about the memory image.
- `windows.pslist` – lists active processes.
- `windows.cmdline` – displays process command lines.
- `windows.handles` – examines process handles, including possible LSASS access.
- `windows.hashdump` – attempts to extract password hashes from supported memory artifacts.
- `windows.lsadump` – examines LSASS-related credential artifacts.
- `windows.netscan` – identifies network connections.
- `grep` and `cat` – filter and review saved results.

**Investigation focus:** Determine whether process activity and memory artifacts support suspected credential access. A command being executed successfully does not automatically establish that credentials were dumped.

### Incident 2 – Cobalt Strike Beacon

**Scenario:** EDR flags suspicious network connections on a workstation. The memory dump is suspected to contain a Cobalt Strike beacon.

**Investigation objectives:**
- Identify suspicious processes such as `rundll32` or `svchost`.
- Examine possible DLL injection.
- Dump suspicious memory regions.
- Search for possible C2 indicators.
- Inspect network connections and named pipes.

**Commands and plugins used:**
- `windows.pslist` – identifies running processes.
- `windows.malfind` – searches for potentially suspicious injected memory regions.
- `windows.dumpfiles` – extracts supported file-backed memory artifacts.
- `windows.netscan` – examines network connections.
- `windows.handles` – examines process handles and named pipes.
- `strings` and `grep` – search extracted data for URLs, domains and suspicious patterns.

**Investigation focus:** Look for a combination of suspicious process behaviour, memory regions, network activity and communication artifacts. No single indicator should be treated as conclusive proof of Cobalt Strike.

### Incident 3 – Process Injection into explorer.exe

**Scenario:** Antivirus reports possible shellcode injection into `explorer.exe`. A memory dump is available for investigation.

**Investigation objectives:**
- Identify the Explorer process.
- Examine suspicious memory regions.
- Extract relevant memory data.
- Search for embedded URLs or domains.
- Review thread activity.
- Understand process parent-child relationships.

**Commands and plugins used:**
- `windows.pslist` – identifies the Explorer process.
- `windows.malfind` – identifies potentially suspicious memory regions.
- `windows.dumpfiles` – extracts supported memory-backed artifacts.
- `windows.threads` – examines process threads.
- `windows.pstree` – displays process relationships.
- `strings` and `grep` – search extracted data for possible indicators.

**Investigation focus:** Determine whether Explorer contains suspicious memory or thread behaviour that could indicate injection. Findings require contextual validation because legitimate software can also create unusual memory regions.

### Incident 4 – Hidden Rootkit (DKOM)

**Scenario:** The user reports system slowness. EDR does not show suspicious processes, but network logs indicate unusual traffic. Investigators suspect a process may be hidden through Direct Kernel Object Manipulation (DKOM).

**Investigation objectives:**
- Compare different process enumeration methods.
- Identify possible hidden process candidates.
- Investigate candidate process command lines and handles.
- Review network activity.
- Dump a candidate process for further analysis.

**Commands and plugins used:**
- `windows.pslist` – lists processes using active process-list structures.
- `windows.psscan` – scans memory for process objects.
- `awk` and `sort` – extract and normalise process ID lists.
- `comm -23` – identifies entries present in one sorted list but absent from the other.
- `cat` – displays candidate process IDs.
- `windows.cmdline` – examines process command lines.
- `windows.handles` – examines process handles.
- `windows.netscan` – examines network connections.
- `windows.memdump` – dumps process memory.

**Investigation focus:** Compare process enumeration results to identify discrepancies. A process found by `psscan` but not `pslist` is a candidate for further investigation, not automatic proof of a rootkit.

### Incident 5 – Ransomware Encryption Process

**Scenario:** Files on a workstation are reportedly being encrypted. A memory dump is captured during the suspected incident. Investigators need to identify the responsible process and look for encryption or C2-related artifacts.

**Investigation objectives:**
- Identify suspicious processes.
- Review command-line activity.
- Search for encrypted-file extensions and ransom-note references.
- Examine registry persistence locations.
- Dump process memory.
- Search for possible encryption-key material.
- Review network connections.

**Commands and plugins used:**
- `windows.pslist` – identifies running processes.
- `windows.cmdline` – examines process command lines.
- `windows.filescan` – searches memory for file objects.
- `windows.registry.hivelist` – identifies registry hives.
- `windows.registry.printkey` – examines a specified registry key.
- `windows.memdump` – dumps process memory.
- `strings` and `grep` – search for suspicious commands, file extensions and possible key-like strings.
- `windows.netscan` – examines network connections.

**Investigation focus:** Correlate suspicious process activity, file references, persistence artifacts and network connections. A hexadecimal-looking string is not necessarily an encryption key; it must be validated.

## Investigation Workflow

The five incidents follow a common forensic workflow:

1. **Memory image identification** – establish the memory image and inspect its system information.
2. **Process enumeration** – identify active processes and their command lines.
3. **Suspicious activity investigation** – inspect handles, memory regions, threads and process relationships.
4. **Artifact extraction** – preserve relevant memory and readable indicators for review.
5. **Network investigation** – identify suspicious connections and possible C2 indicators.
6. **Evidence correlation** – compare findings across multiple plugins and incident context.
7. **Documentation** – record observations, evidence, limitations and recommended next steps.

## Key Findings and Investigation Areas

The lab covers five security investigation scenarios:

| Incident | Main investigation area |
|---|---|
| Mimikatz Credential Dumping | Possible LSASS access and credential artifacts |
| Cobalt Strike Beacon | Suspicious memory, network connections and named pipes |
| Process Injection | Potential injected memory and thread activity |
| Hidden Rootkit (DKOM) | Differences between process enumeration methods |
| Ransomware Encryption | Suspicious processes, file artifacts and persistence |

**Evidence limitation:** The supplied command list describes the investigations and the artifacts being queried. It does not include the complete plugin outputs needed to confirm every suspected attack. Therefore, these are investigation scenarios and findings areas, not five independently verified malware infections.

## Skills Practised

- Windows memory forensics
- Volatility 3 plugin usage
- Process and command-line investigation
- LSASS and credential-access investigation
- Memory injection analysis
- Process enumeration and DKOM investigation
- Ransomware behaviour investigation
- Network artifact analysis
- Evidence preservation and correlation
- SOC incident investigation and documentation

## Important Notes

- Perform memory analysis only on authorised forensic images.
- Preserve the original memory dump and analyse a working copy.
- Record tool versions and command outputs.
- Validate suspicious findings using multiple artifacts.
- Do not treat a plugin result or keyword match as conclusive proof without context.
- Protect credential-related artifacts because they may contain sensitive information.

## Conclusion

Day 16 provided practical exposure to Windows memory forensics through five simulated incident scenarios. Using Volatility 3 and supporting Linux utilities, the investigation workflow explored how analysts can examine process activity, credential-access indicators, memory injection, hidden processes, ransomware behaviour and network artifacts.

The main takeaway is that memory forensics provides visibility into a system's runtime state that may not be available through ordinary disk-based investigation. Effective incident response depends on correlating multiple artifacts, validating findings and documenting evidence accurately.

---

**Project:** GraySentinel – Day 16  
**Focus:** Memory Forensics with Volatility 3  
**Incidents:** 5  
**Environment:** Kali Linux  
**Memory Image:** `memory.dmp`  
**Primary Tool:** Volatility 3
