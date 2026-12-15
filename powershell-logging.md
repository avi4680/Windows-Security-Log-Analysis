# PowerShell Logging

## 1. Objective

Configure PowerShell logging and examine the events generated during command execution.

## 2. Log Source

**Log:** Microsoft-Windows-PowerShell/Operational

**Location:** Event Viewer → Applications and Services Logs → Microsoft → Windows → PowerShell → Operational

## 3. Logging Policies Configured

The following policies were enabled through Group Policy:

### Module Logging
Records details about PowerShell module activity.

### Script Block Logging
Records processed PowerShell script blocks, providing visibility into executed commands and scripts.

### Script Execution
Configures PowerShell script execution logging through the relevant Group Policy setting.

## 4. Important Event IDs

| Event ID | Description |
|---|---|
| 4103 | Module Logging |
| 4104 | Script Block Logging |

## 5. Lab Activities

- Configured PowerShell logging policies.
- Verified the Script Block Logging registry policy.
- Executed test PowerShell commands.
- Generated test activity using `Write-Output`.
- Inspected the PowerShell Operational event log.
- Verified Event IDs 4103 and 4104.
- Captured screenshots as evidence.

## 6. SOC Relevance

PowerShell logs can help analysts investigate:

- Suspicious command execution.
- Script-based activity.
- Unusual PowerShell usage.
- Potential misuse of administrative tools.

PowerShell logging provides useful visibility, but an event by itself does not establish malicious intent.

## 7. Evidence

Screenshots are stored in:

`screenshots/powershell-logging/`

## 8. Next Steps

- Investigate suspicious PowerShell commands.
- Examine script execution activity.
- Correlate PowerShell events with Windows Security and Sysmon events.
- Analyse the collected events in Splunk.
