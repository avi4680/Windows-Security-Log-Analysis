# PowerShell Logging and Event Verification

## 1. Objective

Configure PowerShell logging in the Windows lab environment and examine the events generated during PowerShell command and script execution.

The objective is to understand how PowerShell activity is recorded in Windows Event Logs and how this information can support security monitoring and investigation.

## 2. Log Source

**Log:** Microsoft-Windows-PowerShell/Operational

**Location:**

Event Viewer → Applications and Services Logs → Microsoft → Windows → PowerShell → Operational

This event log records PowerShell-related operational activity, including module and script-block logging events when the corresponding policies are enabled.

## 3. Logging Configuration

PowerShell-related Group Policy settings were configured through the Group Policy Editor.

The following settings were enabled:

### A. Turn on Module Logging

Module Logging records details about PowerShell module activity.

It helps provide visibility into commands and module operations performed during PowerShell execution.

**Relevant Event ID:** 4103

### B. Turn on PowerShell Script Block Logging

Script Block Logging records the content of PowerShell script blocks processed by the PowerShell engine.

This provides visibility into commands and scripts being processed, which can help analysts investigate potentially suspicious PowerShell activity.

**Relevant Event ID:** 4104

### C. Turn on Script Execution

This setting controls the PowerShell script execution policy.

It determines which scripts are permitted to execute based on the configured execution policy.

**Important distinction:** This is an execution-control setting, not an event-logging policy. It should not be confused with Module Logging or Script Block Logging.

## 4. Important PowerShell Event IDs

| Event ID | Description | Purpose |
|---|---|---|
| 4103 | Module Logging | Records PowerShell module activity. |
| 4104 | Script Block Logging | Records processed PowerShell script-block content. |

These events can provide useful information about PowerShell activity during security investigations.

## 5. Lab Activities

The following activities were performed:

- Opened the Group Policy Editor.
- Enabled Module Logging.
- Enabled PowerShell Script Block Logging.
- Configured the Turn on Script Execution setting.
- Verified the relevant logging configuration.
- Executed test PowerShell commands using `Write-Output`.
- Opened the PowerShell Operational event log.
- Located and inspected Event IDs 4103 and 4104.
- Captured screenshots documenting the configuration and generated events.

## 6. Evidence

### PowerShell Group Policy Configuration

The screenshot shows the PowerShell-related Group Policy settings configured in the lab.

![PowerShell Group Policy Configuration](screenshots/powershell-logging/Screenshot%202026-12-14%20143745.png)

### PowerShell Operational Events

The screenshot shows the PowerShell Operational log with Event IDs 4103 and 4104.

![PowerShell Operational Event Verification](screenshots/powershell-logging/Screenshot%202026-12-14%20150216.png)

## 7. SOC Relevance

PowerShell logging provides useful visibility into activity occurring on Windows systems.

Security analysts can use these logs to investigate:

- Suspicious PowerShell command execution.
- Script-based activity.
- Unusual PowerShell usage.
- Potential misuse of administrative tools.
- Commands and script blocks that may require further investigation.

For effective investigation, analysts should examine the event timestamp, user context, script-block content, commands executed, and surrounding system activity.

**Important:** The presence of a PowerShell event does not automatically indicate malicious activity. Legitimate administrative operations can also generate these events. Investigation requires examining the context and behaviour.

## 8. Current Progress

| Activity | Status |
|---|---|
| Module Logging configuration | Completed |
| Script Block Logging configuration | Completed |
| Script Execution setting configuration | Completed |
| Test PowerShell activity generated | Completed |
| Event ID 4103 verification | Completed |
| Event ID 4104 verification | Completed |
| Suspicious PowerShell activity investigation | Pending |
| Correlation with Windows Security and Sysmon events | Pending |
| Splunk-based investigation | In Progress |

## 9. Next Steps

- Examine additional PowerShell script-block events.
- Investigate potentially suspicious commands and scripts.
- Understand the context of PowerShell execution.
- Correlate PowerShell events with Windows Security and Sysmon telemetry.
- Develop Splunk searches for PowerShell event investigation.
- Document relevant findings and potential detection opportunities.

## 10. Conclusion

PowerShell logging was configured in the Windows lab environment, and test activity was generated to verify the corresponding operational events.

Event IDs 4103 and 4104 were successfully located and examined in Event Viewer.

Further investigation of suspicious PowerShell activity, event correlation, and Splunk-based analysis remains part of the ongoing project.
