# Windows Security Log Analysis & Threat Detection

**Project Status:** In Progress

## 1. Project Objective

Build a practical SOC investigation lab using Windows Event Viewer, Sysmon, PowerShell, and Splunk to analyse security events, investigate suspicious activity, correlate logs, and document investigation findings.

## 2. Lab Environment

| Component | Purpose | Status |
|---|---|---|
| Windows Server 2022 Standard Evaluation | Generate Windows security and endpoint events | Set up |
| Windows Event Viewer | Monitor and investigate Windows logs | Used |
| PowerShell 5.1 | Generate and inspect PowerShell events | Configured |
| Sysmon | Collect detailed endpoint activity | Installed |
| Splunk | Log ingestion and investigation | Installed; ingestion pending |

## 3. Project Activities

### A. Windows Security Log Analysis

- Explored Windows Security logs using Event Viewer.
- Configured and examined authentication-related logging.
- Worked with:
  - Event ID 4624 — Successful logon.
  - Event ID 4625 — Failed logon.
- Generated test activity and inspected the corresponding security events.
- Captured screenshots as evidence.

**Status:** Initial logging and event analysis completed.

### B. Sysmon Event Analysis

- Downloaded, extracted, and installed Sysmon in the Windows Server lab environment.
- Prepared the environment for detailed endpoint activity monitoring.
- Captured installation-related evidence.

Relevant event types to investigate:

- Event ID 1 — Process Creation.
- Event ID 3 — Network Connection.
- Event ID 10 — Process Access.

**Status:** Installation completed; event analysis and investigation pending.

### C. Suspicious Activity Investigation and Event Correlation

- Configured PowerShell logging through Group Policy.
- Enabled Module Logging, Script Block Logging, and Script Execution logging.
- Verified PowerShell Operational events:
  - Event ID 4103 — Module Logging.
  - Event ID 4104 — Script Block Logging.
- Generated test PowerShell activity and verified the resulting events.

**Next steps:**
- Investigate suspicious PowerShell activity.
- Examine unusual process execution.
- Correlate relevant security and endpoint events.
- Develop event timelines.

**Status:** Logging configuration and initial verification completed; investigation and correlation pending.

### D. Investigation Documentation and Detection Opportunities

The project will include documentation of investigation procedures, evidence, event timelines, findings, and potential detection opportunities.

**Planned activities:**
- Document investigation scenarios and findings.
- Record relevant event IDs and their significance.
- Develop and test Splunk searches.
- Identify potential detection opportunities based on observed activity.

**Status:** Documentation structure and evidence collection in progress.

## 4. Pending Work

- Verify Splunk Web access.
- Configure Windows log ingestion into Splunk.
- Ingest and analyse Windows Security, PowerShell, and Sysmon events.
- Develop and test detection searches.
- Perform practical investigations involving authentication failures and suspicious process activity.
- Correlate events and prepare investigation timelines.
- Complete the final investigation report.

## 5. Evidence Organization

```text
screenshots/
├── Windows-Security-Logs/
├── PowerShell-Logging/
├── Sysmon-Setup/
├── Sysmon-Events/
└── Splunk-Analysis/
```

## 6. Current Progress Summary

The Windows Server lab has been established. Windows Security and PowerShell logging have been configured and tested, and Sysmon has been installed.

The project is currently moving toward Splunk integration, followed by endpoint activity analysis, event correlation, and practical SOC investigations.

**Note:** Splunk ingestion, detection searches, completed investigations, and final reports have not yet been verified as complete.
