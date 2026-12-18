# PowerShell Logging and Event Investigation

## 1. Objective

Configure PowerShell logging in the Windows lab environment and examine events generated during PowerShell command and script execution.

The objective is to understand how PowerShell activity is recorded in Windows Event Logs and how this information can support security monitoring and investigation.

The lab focuses on:

- PowerShell Module Logging.
- PowerShell Script Block Logging.
- PowerShell execution configuration.
- Event IDs 4103 and 4104.
- PowerShell event collection through Splunk Universal Forwarder.
- Security investigation opportunities using PowerShell telemetry.

---

## 2. PowerShell Operational Log Source

**Log:** Microsoft-Windows-PowerShell/Operational

**Location:**

```text
Event Viewer
    → Applications and Services Logs
        → Microsoft
            → Windows
                → PowerShell
                    → Operational
```

This event log records PowerShell-related operational activity, including module and script-block logging events when the corresponding policies are enabled.

It can provide useful visibility into commands, scripts and module operations processed by the PowerShell engine.

---

## 3. PowerShell Logging Configuration

PowerShell-related Group Policy settings were configured through the Group Policy Editor.

The following settings were enabled or configured.

### 3.1 Turn on Module Logging

Module Logging records details about PowerShell module activity.

It provides visibility into module-related command execution and operations.

**Relevant Event ID:** `4103`

### 3.2 Turn on PowerShell Script Block Logging

Script Block Logging records the content of script blocks processed by the PowerShell engine.

This provides visibility into PowerShell commands and scripts and can help analysts investigate potentially suspicious script activity.

**Relevant Event ID:** `4104`

### 3.3 Turn on Script Execution

The Turn on Script Execution policy controls which PowerShell scripts are permitted to execute based on the configured execution policy.

**Important distinction:** This is an execution-control setting, not an event-logging policy. It should not be confused with Module Logging or Script Block Logging.

### Configuration Summary

| Policy | Purpose | Relevant Event ID |
|---|---|---|
| Module Logging | Records module activity | 4103 |
| Script Block Logging | Records processed script-block content | 4104 |
| Turn on Script Execution | Controls script execution policy | Not a logging Event ID |

---

## 4. Important PowerShell Event IDs

| Event ID | Description | Investigation Purpose |
|---|---|---|
| 4103 | Module Logging | Records PowerShell module activity. |
| 4104 | Script Block Logging | Records processed PowerShell script-block content. |

### Event ID 4103 — Module Logging

Records details about PowerShell module activity when Module Logging is enabled.

**Investigation relevance:**

- Examine module-related command execution.
- Understand PowerShell activity.
- Review operations performed through PowerShell modules.
- Investigate unexpected use of PowerShell functionality.

### Event ID 4104 — Script Block Logging

Records script-block content processed by the PowerShell engine when Script Block Logging is enabled.

**Investigation relevance:**

- Examine commands and scripts processed by PowerShell.
- Investigate potentially suspicious script content.
- Understand PowerShell execution behaviour.
- Review script activity during a security investigation.

**Important:** PowerShell events do not automatically indicate malicious activity. Legitimate administrative commands and routine operations can also generate these events.

Analysts should examine the script content, account context, timestamp and surrounding activity before drawing conclusions.

---

## 5. Lab Activities

The following activities were performed in the Windows Server lab environment:

1. Opened the Group Policy Editor.
2. Enabled Module Logging.
3. Enabled PowerShell Script Block Logging.
4. Configured the Turn on Script Execution setting.
5. Verified the relevant logging configuration.
6. Executed test PowerShell commands using `Write-Output`.
7. Opened the PowerShell Operational event log.
8. Located and inspected Event IDs 4103 and 4104.
9. Captured screenshots documenting the configuration and generated events.

Example test command:

```powershell
Write-Output "PowerShell logging test"
```

This generated test activity for examining PowerShell logging behaviour.

---

## 6. Local Event Verification

After configuring the logging policies, the PowerShell Operational log was inspected through Event Viewer.

Event IDs 4103 and 4104 were successfully located and examined during the earlier logging exercise.

| Event ID | Description | Local Verification |
|---|---|---|
| 4103 | Module Logging | Verified |
| 4104 | Script Block Logging | Verified |

The verification demonstrated that the configured PowerShell logging policies were producing relevant operational events in the local Windows environment.

### Screenshot Evidence

**PowerShell Group Policy Configuration**

The screenshot documents the PowerShell-related Group Policy settings configured in the lab.

![PowerShell Group Policy Configuration](screenshots/powershell-logging/Screenshot%202026-12-14%20143745.png)

**PowerShell Operational Events**

The screenshot documents the PowerShell Operational log with Event IDs 4103 and 4104.

![PowerShell Operational Event Verification](screenshots/powershell-logging/Screenshot%202026-12-14%20150216.png)

---

## 7. Splunk Integration

PowerShell Operational logs were configured as an input in Splunk Universal Forwarder.

The relevant configuration was:

```ini
[WinEventLog://Microsoft-Windows-PowerShell/Operational]
disabled = 0
index = windows_lab
renderXml = 1
```

This configuration enables collection of the PowerShell Operational event channel and specifies the `windows_lab` index as its destination.

The Universal Forwarder sent the collected events to Splunk Enterprise on the main Windows machine.

### Ingestion Verification

PowerShell Operational events appeared in Splunk searches against the `windows_lab` index.

Two separate ingestion checks returned the following snapshots:

| Check | PowerShell Operational Events |
|---|---:|
| Initial ingestion check | 32 |
| Later ingestion check | 38 |

These counts represent separate search results and depend on their selected time windows.

They confirm that PowerShell Operational data was reaching Splunk.

**Important distinction:** The forwarding checks verified ingestion of the PowerShell Operational channel. They should not be interpreted as independent confirmation that every locally observed Event ID 4103 or 4104 record was individually identified in Splunk.

---

## 8. Splunk Searches for PowerShell Events

The following SPL queries can be used to investigate PowerShell Operational data in the dedicated index.

### 8.1 Search PowerShell Operational Events

```spl
index=windows_lab sourcetype="XmlWinEventLog:Microsoft-Windows-PowerShell/Operational" earliest=-24h
| table _time host source sourcetype _raw
| sort 0 _time
```

This displays the raw PowerShell Operational events received by Splunk.

### 8.2 Identify Event IDs 4103 and 4104

```spl
index=windows_lab sourcetype="XmlWinEventLog:Microsoft-Windows-PowerShell/Operational" earliest=-24h
| rex "<EventID>(?<EventCode>\d+)</EventID>"
| search EventCode=4103 OR EventCode=4104
| table _time host EventCode _raw
| sort 0 _time
```

This query filters the PowerShell Operational records for Module Logging and Script Block Logging events.

### 8.3 Count PowerShell Events by Event ID

```spl
index=windows_lab sourcetype="XmlWinEventLog:Microsoft-Windows-PowerShell/Operational" earliest=-24h
| rex "<EventID>(?<EventCode>\d+)</EventID>"
| stats count by EventCode
| sort - count
```

This provides an event distribution by Event ID within the selected search period.

### 8.4 Review Script Block Events

```spl
index=windows_lab sourcetype="XmlWinEventLog:Microsoft-Windows-PowerShell/Operational" earliest=-24h
| rex "<EventID>(?<EventCode>\d+)</EventID>"
| search EventCode=4104
| table _time host _raw
| sort 0 _time
```

This query focuses on Script Block Logging events.

Analysts can review the available event content to understand what PowerShell script blocks were processed.

---

## 9. SOC Relevance

PowerShell logging provides useful visibility into activity occurring on Windows systems.

Security analysts can use these logs to investigate:

### Suspicious PowerShell Execution

Unusual PowerShell commands or unexpected script execution may require further investigation.

### Script-Based Activity

Event ID 4104 can provide script-block content that helps analysts understand what was processed by the PowerShell engine.

### Module Activity

Event ID 4103 can provide information about PowerShell module operations.

### Administrative Tool Misuse

PowerShell is a legitimate administrative tool, but it can also be misused.

Its execution should be examined in context, especially when associated with unexpected accounts, unusual timestamps or suspicious surrounding activity.

### Incident Investigation

PowerShell logs can be examined alongside Windows Security and other endpoint telemetry to build a more complete investigation timeline.

---

## 10. Security and GRC Relevance

PowerShell logging is relevant to security monitoring, auditability and endpoint visibility.

### Audit Logging

Enabling appropriate PowerShell logging helps maintain records of script and module activity.

### Monitoring Coverage

Module Logging and Script Block Logging provide different types of visibility.

Both should be configured according to the organisation's monitoring requirements.

### Evidence Availability

Centralised PowerShell log collection can help investigators access endpoint activity through a SIEM.

### Data Protection

Script-block logs may contain sensitive information, depending on the content being executed.

Access controls, retention policies and appropriate handling procedures should therefore be considered.

### Control Validation

Enabling a logging policy is only one part of the process.

The resulting events should be checked locally and, when centralised collection is configured, verified in the SIEM as well.

---

## 11. Current Progress

| Activity | Status | Notes |
|---|---|---|
| Module Logging configuration | Completed | Configured through Group Policy |
| Script Block Logging configuration | Completed | Configured through Group Policy |
| Script Execution setting | Completed | Configured |
| Test PowerShell activity | Completed | `Write-Output` used |
| Event ID 4103 verification | Completed | Examined locally |
| Event ID 4104 verification | Completed | Examined locally |
| PowerShell Operational forwarding | Verified | Events appeared in `windows_lab` |
| Splunk searches for PowerShell events | Documented | SPL queries provided |
| Suspicious PowerShell investigation | Pending | No confirmed malicious activity |
| Correlation with Windows Security and Sysmon | Pending | Further investigation required |

---

## 12. Future Improvements

The following work remains relevant:

1. Examine additional Event ID 4104 script-block records.
2. Investigate PowerShell commands that require further scrutiny.
3. Review account and host context associated with PowerShell activity.
4. Develop reusable Splunk searches for suspicious PowerShell behaviour.
5. Correlate PowerShell activity with Windows Security authentication events.
6. Verify Sysmon ingestion before attempting cross-source endpoint correlation.
7. Review logging retention and access controls.
8. Document findings and potential detection opportunities.

---

## 13. Conclusion

PowerShell logging was configured in the Windows Server lab environment using Module Logging, Script Block Logging and the script execution policy setting.

Test activity was generated using PowerShell commands, and Event IDs 4103 and 4104 were successfully located and examined in Event Viewer.

The PowerShell Operational channel was also configured in Splunk Universal Forwarder, and PowerShell Operational events were verified in the `windows_lab` index.

The exercise demonstrated how PowerShell logging can support endpoint visibility, security monitoring and incident investigation.

Further work includes investigating additional script-block events, developing detection searches and correlating PowerShell activity with other verified security telemetry.

---

## 14. References

- [Microsoft Learn — about_Logging_Windows](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_logging_windows)
- [Microsoft Learn — PowerShell Logging](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_logging)
- [Microsoft Learn — Group Policy Overview](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/group-policy/group-policy-overview)
- [Splunk Documentation — Windows Event Log Monitoring](https://docs.splunk.com/Documentation/Splunk/latest/Data/MonitorWindowseventlogdata)
