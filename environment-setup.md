# Environment Setup

## 1. Overview

This document describes the lab environment used for the Windows Security Log Analysis & Threat Detection project.

The lab is designed to generate, collect, and investigate Windows security and endpoint events in a controlled virtual environment.

## 2. Lab Environment

| Component | Details |
|---|---|
| Operating System | Windows Server 2022 Standard Evaluation |
| Installation Type | Desktop Experience |
| Build | 20348 |
| PowerShell | Windows PowerShell 5.1 |
| Log Monitoring | Windows Event Viewer |
| Endpoint Monitoring | Sysmon |
| SIEM | Splunk |

## 3. Tools Used

### Windows Event Viewer
Used to inspect Windows Security and PowerShell Operational logs.

### PowerShell
Used to execute test commands, configure logging, and inspect generated events.

### Sysmon
Installed to collect detailed system activity, including process and network-related events.

### Splunk
Installed on the main Windows machine for future log ingestion, searching, and analysis.

## 4. Logging Configuration

The lab includes the following logging sources:

- Windows Security Logs
- PowerShell Operational Logs
- Sysmon Operational Logs

PowerShell logging policies configured through Group Policy:

- Module Logging
- Script Block Logging
- Script Execution

## 5. Current Setup Status

| Task | Status |
|---|---|
| Windows Server VM setup | Completed |
| PowerShell logging configuration | Completed |
| Windows Security event verification | Completed |
| PowerShell event verification | Completed |
| Sysmon installation | Completed |
| Splunk installation | Completed |
| Splunk log ingestion | Pending |

## 6. Evidence

Screenshots documenting the lab configuration and verification are maintained in the `screenshots/` directory.

## 7. Next Steps

- Verify Sysmon event collection.
- Configure Windows event ingestion into Splunk.
- Analyse authentication and endpoint activity.
- Develop and test detection searches.
