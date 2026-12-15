# Sysmon Setup

## 1. Objective

Install Sysmon to extend Windows endpoint visibility and prepare the lab for process and network activity investigation.

## 2. About Sysmon

Sysmon (System Monitor) is a Windows system service and device driver that records detailed system activity in the Windows Event Log.

It provides additional visibility beyond standard Windows Security logging.

## 3. Installation Environment

| Component | Details |
|---|---|
| Operating System | Windows Server 2022 |
| Tool | Microsoft Sysmon |
| Installation | Completed |
| Event Analysis | Pending |

## 4. Installation Activities

- Downloaded Sysmon.
- Extracted the downloaded package.
- Installed Sysmon in the Windows Server lab environment.
- Captured installation-related evidence.

## 5. Important Sysmon Event IDs

| Event ID | Description |
|---|---|
| 1 | Process creation |
| 3 | Network connection |
| 10 | Process access |

These event types will be examined during the endpoint investigation phase.

## 6. Event Log Location

Sysmon events are available through:

Event Viewer → Applications and Services Logs → Microsoft → Windows → Sysmon → Operational

## 7. SOC Relevance

Sysmon can help analysts investigate:

- Unusual process execution.
- Unexpected network connections.
- Suspicious process access activity.
- Relationships between processes and other endpoint events.

The availability of individual event types depends on Sysmon configuration and the activity being monitored.

## 8. Evidence

Screenshots are stored in:

`screenshots/sysmon-setup/`

## 9. Next Steps

- Verify Sysmon service status and event collection.
- Examine generated Sysmon events.
- Configure and verify the required event collection.
- Ingest Sysmon logs into Splunk.
- Investigate suspicious process and endpoint activity.
