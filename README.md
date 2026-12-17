# Windows Security Log Analysis & Threat Detection

**Project Status: In Progress**

A practical SOC-focused cybersecurity lab for understanding Windows security events, monitoring endpoint activity, and developing investigation skills using Windows Event Viewer, PowerShell, Sysmon, and Splunk.

## 1. Project Objective

The objective of this project is to develop practical skills in Windows security monitoring and SOC investigations.

The lab focuses on:

- Analysing Windows authentication events.
- Monitoring PowerShell activity.
- Examining endpoint events using Sysmon.
- Understanding suspicious process and system activity.
- Exploring security event analysis using Splunk.
- Documenting findings and potential detection opportunities.

## 2. Tools and Technologies

| Tool / Technology | Purpose |
|---|---|
| Windows Event Viewer | Inspect Windows Security and operational logs |
| PowerShell 5.1 | Configure logging and generate test activity |
| Microsoft Sysmon | Monitor detailed endpoint activity |
| Group Policy Editor | Configure Windows and PowerShell logging |
| Splunk Enterprise | Search and analyse security event data |

## 3. Lab Environment

The initial logging and event verification activities were performed in a Windows Server 2022 Standard Evaluation lab environment.

Splunk Enterprise was installed separately on the main Windows machine.

| Component | Current Progress |
|---|---|
| Windows logging environment | Set up and used |
| Windows Security logging | Configured and tested |
| PowerShell logging | Configured and verified |
| Sysmon | Installed; Event ID 1 verified |
| Splunk Enterprise | Installed |
| Public sample data import | Completed |
| Live Windows log forwarding | Not fully validated |

## 4. Project Modules

### A. Windows Security Log Analysis

**Log Source:** Windows Logs → Security

Worked with authentication-related events to understand how Windows records successful and failed logon activity.

Events examined:

| Event ID | Description |
|---|---|
| 4624 | Successful Logon |
| 4625 | Failed Logon |

Activities performed:

- Explored Windows Security logs using Event Viewer.
- Generated test authentication activity.
- Examined successful and failed logon events.
- Inspected relevant event fields, including account names, logon types, failure reasons, and timestamps.
- Captured screenshots for documentation.

**Status:** Initial logging and event verification completed. Further authentication-pattern investigation is pending.

**Documentation:** [Windows Security Logging](windows-security-logging.md)

**Evidence:**

- [Failed Logon Event — 4625](screenshots/windows-security-logs/Screenshot%202026-12-14%20145153.png)
- [Successful Logon Event — 4624](screenshots/windows-security-logs/Screenshot%202026-12-14%20145239.png)

### B. PowerShell Logging and Event Verification

**Log Source:** Microsoft-Windows-PowerShell/Operational

Configured PowerShell-related Group Policy settings to improve visibility into PowerShell activity.

Configuration included:

- Module Logging
- Script Block Logging
- Turn on Script Execution

Verified events:

| Event ID | Description |
|---|---|
| 4103 | Module Logging |
| 4104 | Script Block Logging |

Activities performed:

- Configured PowerShell-related Group Policy settings.
- Verified logging configuration.
- Executed test PowerShell commands.
- Examined PowerShell Operational events.
- Verified Event IDs 4103 and 4104.
- Captured screenshots documenting the configuration and event verification.

**Status:** Logging configuration and initial event verification completed. Investigation of suspicious PowerShell activity is pending.

**Documentation:** [PowerShell Logging](powershell-logging.md)

**Evidence:**

- [PowerShell Group Policy Configuration](screenshots/powershell-logging/Screenshot%202026-12-14%20143745.png)
- [PowerShell Operational Events](screenshots/powershell-logging/Screenshot%202026-12-14%20150216.png)

### C. Sysmon Setup and Initial Event Verification

Installed Microsoft Sysmon to improve endpoint visibility and prepare the lab for process and network activity investigation.

Relevant Sysmon events:

| Event ID | Description |
|---|---|
| 1 | Process Creation |
| 3 | Network Connection |
| 10 | Process Access |

Initial verification:

- Installed Sysmon.
- Opened the Sysmon Operational event log.
- Observed Event ID 1 — Process Creation.
- Examined a process creation event involving `mmc.exe`.
- Observed `services.exe` as its parent process and `SYSTEM` as the user context.

The observed process was a normal Windows administrative process. It was not classified as malicious.

**Status:** Installation and initial Event ID 1 verification completed. Further Sysmon event investigation is pending.

**Documentation:** [Sysmon Setup and Event Verification](sysmon-setup.md)

**Evidence:**

- [Sysmon Process Creation — Event ID 1](screenshots/sysmon-setup/Screenshot%202026-12-14%20151353.png)
- [Additional Sysmon Event Evidence](screenshots/sysmon-setup/Screenshot%202026-12-14%20151431.png)

### D. Splunk Integration and Event Analysis

Installed Splunk Enterprise and explored its capabilities for searching and analysing Windows security event data.

Activities performed:

- Installed and accessed Splunk Enterprise.
- Explored the Add Data workflow.
- Imported a publicly available Windows event sample CSV dataset.
- Confirmed that sample events were available for searching in Splunk.
- Began exploring event sources and search queries.

**Data Source:** [EVTX-ATTACK-SAMPLES](https://github.com/sbousseaden/EVTX-ATTACK-SAMPLES)

**Current Status:**
- Splunk Enterprise installation: Completed.
- Public sample-data import: Completed.
- Live Windows event forwarding: Not fully validated.
- Detection searches and practical investigations: In Progress.

**Important:** Public sample events are distinct from events generated in the lab. Imported sample data should not be represented as live telemetry collected from the lab environment.

## 5. Event ID Reference

The following event IDs are currently relevant to the project:

| Log Source | Event IDs | Verification Status |
|---|---|---|
| Windows Security | 4624, 4625 | Studied and tested |
| PowerShell Operational | 4103, 4104 | Verified |
| Sysmon | 1 | Verified |
| Sysmon | 3, 10 | Pending investigation |

**Documentation:** [Windows Security, PowerShell and Sysmon Event ID Reference](event-id-reference.md)

## 6. Repository Structure

```text
Windows-Security-Log-Analysis/
│
├── README.md
├── environment-setup.md
├── windows-security-logging.md
├── powershell-logging.md
├── sysmon-setup.md
├── event-id-reference.md
│
└── screenshots/
    ├── windows-security-logs/
    │   ├── Screenshot 2026-12-14 145153.png
    │   └── Screenshot 2026-12-14 145239.png
    │
    ├── powershell-logging/
    │   ├── Screenshot 2026-12-14 143745.png
    │   └── Screenshot 2026-12-14 150216.png
    │
    └── sysmon-setup/
        ├── Screenshot 2026-12-14 151353.png
        └── Screenshot 2026-12-14 151431.png
```

## 7. Current Progress and Pending Work

| Area | Progress |
|---|---|
| Windows Security logging | Initial verification completed |
| PowerShell logging | Configuration and verification completed |
| Sysmon | Installed; Event ID 1 verified |
| Splunk Enterprise | Installed |
| Public sample-data import | Completed |
| Live Windows log forwarding | Pending validation |
| Authentication anomaly investigation | Pending |
| Suspicious PowerShell investigation | Pending |
| Further Sysmon event analysis | Pending |
| Splunk detection searches | In Progress |
| Event correlation and timelines | Pending |
| Final investigation report | Pending |

## 8. Next Steps

The next development stages include:

1. Validate Windows event ingestion into Splunk.
2. Develop and test SPL searches for authentication events.
3. Investigate repeated failed logons and related successful logons.
4. Examine PowerShell script-block activity for suspicious commands.
5. Investigate Sysmon process creation and other available endpoint events.
6. Correlate related events and develop investigation timelines.
7. Document findings and potential detection opportunities.

## 9. Learning Outcomes

Through this project, I am developing practical understanding of:

- Windows authentication and security event logging.
- PowerShell logging and event interpretation.
- Sysmon-based endpoint monitoring.
- Security event investigation and contextual analysis.
- SIEM fundamentals and Splunk search workflows.
- Evidence documentation and investigation methodology.

## 10. Project Scope and Limitations

This is an ongoing practical learning lab, not a production SOC deployment.

Initial logging configuration and event verification have been completed for selected Windows Security, PowerShell, and Sysmon events.

Full event correlation, live Windows log forwarding validation, detection development, and investigation reporting remain in progress.

Individual event IDs or log entries are not treated as proof of malicious activity without supporting context and investigation.

---

**Project Status: In Progress**

Further development will focus on practical event investigation, Splunk-based analysis, event correlation, and documentation of security findings.
