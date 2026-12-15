# Windows Security and Sysmon Event ID Reference

## 1. Purpose

This document serves as a quick reference for important Windows Security, PowerShell, and Sysmon event IDs used in the SOC investigation lab.

## 2. Windows Security Events

| Event ID | Event | Investigation Relevance |
|---|---|---|
| 4624 | Successful Logon | Examine successful account access |
| 4625 | Failed Logon | Investigate unsuccessful authentication attempts |

## 3. PowerShell Events

| Event ID | Event | Investigation Relevance |
|---|---|---|
| 4103 | Module Logging | Examine PowerShell module activity |
| 4104 | Script Block Logging | Examine executed PowerShell script blocks |

## 4. Sysmon Events

| Event ID | Event | Investigation Relevance |
|---|---|---|
| 1 | Process Creation | Examine newly created processes |
| 3 | Network Connection | Examine network connections associated with processes |
| 10 | Process Access | Examine interactions between processes |

**Note:** Sysmon event availability depends on the installed version, configuration, and generated system activity.

## 5. Investigation Approach

When examining an event, consider the following:

- Timestamp of the event.
- Account or process involved.
- Source and destination information, where available.
- Event details and associated fields.
- Related events occurring before or after it.
- Whether the activity is expected or unusual in the lab environment.

## 6. Current Verification Status

| Event IDs | Source | Status |
|---|---|---|
| 4624, 4625 | Windows Security | Studied and tested |
| 4103, 4104 | PowerShell Operational | Verified |
| 1, 3, 10 | Sysmon | Reference for upcoming analysis |

## 7. Important Note

An event ID provides information about an activity, not a definitive security verdict. Investigation requires examining the event details and correlating relevant evidence.

This reference will be updated as additional events are generated and investigated in the lab.
