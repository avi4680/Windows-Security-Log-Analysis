# Windows Security, PowerShell and Sysmon Event ID Reference

## 1. Purpose

This document provides a reference to important Windows Security, PowerShell, and Sysmon Event IDs used in the Windows Security Log Analysis and Threat Detection lab.

These events help security analysts examine authentication activity, PowerShell execution, and endpoint behaviour during security investigations.

## 2. Windows Security Events

Windows Security logs record authentication activity and other security-related operations.

**Log Source:** Windows Logs → Security

| Event ID | Event | Investigation Relevance |
|---|---|---|
| 4624 | Successful Logon | Identifies successful account logons. |
| 4625 | Failed Logon | Identifies unsuccessful authentication attempts. |

### Event ID 4624 — Successful Logon

Records a successful logon to a Windows system.

Useful fields to examine:

- Account Name
- Logon Type
- Workstation Name
- Source Network Address
- Time Created

### Event ID 4625 — Failed Logon

Records an unsuccessful logon attempt.

Useful fields to examine:

- Account Name
- Failure Reason
- Status and Sub Status
- Logon Type
- Source Network Address
- Time Created

**SOC relevance:** These events can help investigate repeated authentication failures, unusual login patterns, and successful logons occurring around suspicious authentication activity.

A failed logon by itself does not confirm a brute-force attack. Analysts should examine frequency, account context, source information, and related events.

## 3. PowerShell Events

PowerShell Operational logs provide visibility into PowerShell-related activity.

**Log Source:** Applications and Services Logs → Microsoft → Windows → PowerShell → Operational

| Event ID | Event | Investigation Relevance |
|---|---|---|
| 4103 | Module Logging | Records PowerShell module activity. |
| 4104 | Script Block Logging | Records processed PowerShell script-block content. |

### Event ID 4103 — Module Logging

Records details about PowerShell module activity when Module Logging is enabled.

It can help analysts understand module-related command execution.

### Event ID 4104 — Script Block Logging

Records PowerShell script-block content processed by the PowerShell engine when Script Block Logging is enabled.

It can help analysts examine commands and scripts that may require further investigation.

**SOC relevance:** These events can help identify unusual PowerShell usage, suspicious commands, and potentially harmful script execution.

The presence of a PowerShell event does not automatically indicate malicious activity. Context and command behaviour must be examined.

## 4. Sysmon Events

Sysmon provides additional endpoint telemetry, including process creation and other system activity.

**Log Source:** Applications and Services Logs → Microsoft → Windows → Sysmon → Operational

| Event ID | Event | Investigation Relevance |
|---|---|---|
| 1 | Process Creation | Records newly created processes and their execution details. |
| 3 | Network Connection | Records network connections associated with processes. |
| 10 | Process Access | Records one process accessing another process. |

### Event ID 1 — Process Creation

Records process creation activity.

Useful fields to examine:

- Process Image
- Command Line
- User
- Process ID
- Parent Image
- Parent Process ID
- Timestamp

### Event ID 3 — Network Connection

Records network connection activity associated with processes when enabled in the Sysmon configuration.

Useful fields to examine:

- Process Image
- Source IP and Port
- Destination IP and Port
- Protocol
- Timestamp

### Event ID 10 — Process Access

Records when one process accesses another process.

This can help investigate potentially suspicious interactions between processes.

**Important:** The availability of individual Sysmon event types depends on the installed configuration and generated system activity. An event ID alone is not proof of malicious behaviour.

## 5. Investigation Approach

When examining Windows security events, analysts should consider:

1. **Timestamp:** When did the event occur?
2. **Account or process:** Which user account or process was involved?
3. **Source information:** Where did the activity originate, when available?
4. **Event details:** What action was recorded?
5. **Related activity:** Were there other relevant events before or after it?
6. **Context:** Is the activity expected for the system and user?

Correlating related events can help build a clearer picture of system activity and identify behaviour that requires further investigation.

## 6. Current Verification Status

The following table distinguishes events that were actually examined in the lab from events included as references for future investigation.

| Event IDs | Source | Verification Status |
|---|---|---|
| 4624, 4625 | Windows Security | Studied and tested |
| 4103, 4104 | PowerShell Operational | Verified |
| 1 | Sysmon Operational | Verified — process creation observed |
| 3, 10 | Sysmon Operational | Pending investigation |

### Initial Sysmon Observation

During the initial Sysmon examination, Event ID 1 was observed recording the creation of `mmc.exe`.

The event showed:

- Process: `mmc.exe`
- Parent Process: `services.exe`
- User: `SYSTEM`

This was a benign process creation observation and confirmed that Sysmon was recording process creation activity.

Further investigation of process behaviour and other Sysmon event types remains pending.

## 7. Next Steps

- Investigate repeated failed authentication attempts.
- Examine successful logons in relation to failed authentication activity.
- Investigate PowerShell script-block content.
- Examine additional Sysmon process creation events.
- Verify and investigate Sysmon Event IDs 3 and 10 when available.
- Develop and test Splunk searches for the relevant event sources.
- Correlate Windows Security, PowerShell, and Sysmon events.
- Document investigation findings and event timelines.

## 8. Conclusion

This reference documents the main Windows Security, PowerShell, and Sysmon Event IDs used in the lab.

Initial verification of Windows Security events 4624 and 4625, PowerShell events 4103 and 4104, and Sysmon Event ID 1 has been completed.

Further endpoint investigation, event correlation, and Splunk-based detection development remain part of the ongoing project.
