# Sysmon Setup and Initial Event Verification

## 1. Objective

Install and configure Microsoft Sysmon to improve Windows endpoint visibility and prepare the lab for investigating process execution, network connections, and other system activity.

## 2. About Sysmon

**Sysmon (System Monitor)** is a Windows system service and device driver that records detailed system activity in the Windows Event Log.

It provides additional visibility beyond standard Windows Security logging and helps security analysts investigate endpoint activity.

Sysmon events are recorded in:

`Event Viewer → Applications and Services Logs → Microsoft → Windows → Sysmon → Operational`

## 3. Installation Environment

| Component | Details |
|---|---|
| Operating System | Windows Server 2022 Standard Evaluation |
| Tool | Microsoft Sysmon |
| Installation | Completed |
| Event Log Verification | Completed |
| Further Event Investigation | In Progress |

## 4. Installation Activities

The following activities were performed in the lab environment:

- Downloaded the Sysmon package.
- Extracted the downloaded package.
- Installed Sysmon in the Windows Server lab environment.
- Opened the Sysmon Operational event log through Event Viewer.
- Inspected generated process creation events.
- Captured screenshots as evidence.

## 5. Important Sysmon Event IDs

The following event IDs are relevant to endpoint investigation:

| Event ID | Event | Investigation Relevance |
|---|---|---|
| 1 | Process Creation | Records newly created processes and their execution details. |
| 3 | Network Connection | Records network connections associated with processes. |
| 10 | Process Access | Records one process accessing another process. |

**Note:** The availability of individual Sysmon events depends on the Sysmon configuration and the activity occurring on the system.

## 6. Initial Event Verification

### Event ID 1 — Process Creation

During the initial examination of the Sysmon Operational log, Event ID 1 was observed.

The inspected event contained the following details:

| Field | Observed Value |
|---|---|
| Event ID | 1 |
| Event Type | Process Creation |
| Process Name | `mmc.exe` |
| Process Image | `C:\Windows\System32\mmc.exe` |
| Parent Process | `services.exe` |
| User | `SYSTEM` |

This observation confirmed that Sysmon was recording process creation activity in the lab environment.

The observed process was a normal Windows administrative process. Its presence alone does not indicate malicious activity.

### Evidence

**Sysmon Process Creation Event**

![Sysmon Event ID 1 - Process Creation](screenshots/sysmon-setup/Screenshot%202026-12-14%20151353.png)

**Additional Event ID 1 Screenshot**

![Additional Sysmon Process Creation Evidence](screenshots/sysmon-setup/Screenshot%202026-12-14%20151431.png)

## 7. SOC Relevance

Sysmon provides valuable endpoint telemetry that can help security analysts investigate:

- Unusual or unexpected process execution.
- Suspicious parent-child process relationships.
- Network connections initiated by processes.
- Potential process injection or suspicious process access.
- Relationships between endpoint activity and other security events.

For effective investigation, analysts should examine process names, image paths, command-line arguments, parent processes, user accounts, timestamps, and related events.

An individual Sysmon event does not automatically indicate malicious activity. Context and event correlation are important when determining whether behaviour is suspicious.

## 8. Current Progress

| Activity | Status |
|---|---|
| Sysmon package downloaded and extracted | Completed |
| Sysmon installation | Completed |
| Sysmon Operational log inspected | Completed |
| Event ID 1 process creation verified | Completed |
| Further Event ID 1 investigation | Pending |
| Event ID 3 network connection analysis | Pending |
| Event ID 10 process access analysis | Pending |
| Splunk ingestion and correlation | In Progress |

## 9. Next Steps

- Examine additional Sysmon process creation events.
- Investigate relevant process paths, command-line arguments, and parent-child relationships.
- Examine Event ID 3 network connection activity when available.
- Examine Event ID 10 process access activity when available.
- Integrate Sysmon telemetry with Windows Security and PowerShell logs in Splunk.
- Develop investigation searches and correlate related events into timelines.

## 10. Conclusion

Sysmon was successfully installed in the Windows lab environment, and its Operational log was inspected. An Event ID 1 process creation event was verified, confirming that Sysmon was recording endpoint activity.

Further investigation of Sysmon events, suspicious endpoint behaviour, and Splunk-based event correlation remains part of the ongoing project.
