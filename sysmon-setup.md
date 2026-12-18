# Sysmon Setup and Endpoint Event Verification

## 1. Objective

Install and verify Microsoft Sysmon to improve Windows endpoint visibility and support investigations involving process execution, network connections and other system activity.

This document covers the Sysmon setup performed in the Windows Server lab, locally observed event types, and the status of forwarding Sysmon telemetry to Splunk.

---

## 2. About Sysmon

**Sysmon (System Monitor)** is a Windows system service and device driver from Microsoft Sysinternals.

It records detailed system activity in the Windows Event Log, providing additional endpoint visibility beyond standard Windows Security auditing.

Sysmon events are recorded in:

```text
Event Viewer
    → Applications and Services Logs
        → Microsoft
            → Windows
                → Sysmon
                    → Operational
```

Sysmon is useful for examining process execution, network connections, process access and other endpoint activity.

The event types generated depend on the Sysmon configuration and activity occurring on the system.

---

## 3. Installation Environment

| Component | Details |
|---|---|
| Operating System | Windows Server 2022 Standard Evaluation |
| Tool | Microsoft Sysmon |
| Endpoint | Windows Server VM |
| Installation | Completed |
| Sysmon Service | Running during verification |
| Operational Log | Enabled and recording events |
| Local Event Verification | Completed |
| Splunk Ingestion | Not confirmed |

Sysmon was installed in the Windows Server lab environment.

The service was checked and found running during the local verification exercise.

Example service check:

```powershell
Get-Service sysmon64
```

The Sysmon Operational log was inspected through Windows Event Viewer.

---

## 4. Installation and Verification Activities

The following activities were performed:

- Downloaded the Sysmon package.
- Extracted the downloaded package.
- Installed Sysmon in the Windows Server lab environment.
- Verified the Sysmon service.
- Opened the Sysmon Operational event log.
- Inspected process creation events.
- Examined the local Event ID distribution.
- Configured the Sysmon Operational channel as a Splunk Universal Forwarder input.
- Checked whether Sysmon events appeared in Splunk.

Local Sysmon event generation was verified.

Successful forwarding of Sysmon events to Splunk was not confirmed.

---

## 5. Important Sysmon Event IDs

The following event IDs are relevant to endpoint investigations.

| Event ID | Event | Investigation Relevance |
|---|---|---|
| 1 | Process Creation | Records newly created processes and execution details. |
| 3 | Network Connection | Records network connections associated with processes. |
| 4 | Sysmon Service State Change | Records changes in Sysmon service state. |
| 5 | Process Terminated | Records process termination. |
| 10 | Process Access | Records one process accessing another process. |
| 16 | Sysmon Configuration Change | Records changes to Sysmon configuration. |

### Event ID 1 — Process Creation

Records process creation activity.

Useful fields include:

- Image
- CommandLine
- User
- ProcessId
- ParentImage
- ParentProcessId
- ProcessGuid
- ParentProcessGuid
- Timestamp

This event can help analysts examine executable activity and parent-child process relationships.

### Event ID 3 — Network Connection

Records network connection activity associated with processes when enabled in the Sysmon configuration.

Useful fields include:

- Image
- SourceIp
- SourcePort
- DestinationIp
- DestinationPort
- Protocol
- Timestamp

This event can help investigate unexpected network connections initiated by processes.

### Event ID 4 — Sysmon Service State Change

Records changes in the Sysmon service state.

This can help analysts identify when the monitoring service starts or stops.

### Event ID 5 — Process Terminated

Records process termination activity.

This can help reconstruct process lifecycles and understand when a process stopped running.

### Event ID 10 — Process Access

Records when one process accesses another process.

This can support investigations into unusual interactions between processes, including activity that may be relevant to credential-access investigations.

### Event ID 16 — Sysmon Configuration Change

Records Sysmon configuration changes.

This can help identify changes to endpoint monitoring configuration.

**Important:** The presence of a Sysmon event does not automatically indicate malicious activity. Analysts must examine the event details and surrounding context.

---

## 6. Initial Event Verification

### Event ID 1 — Process Creation

During the initial examination of the Sysmon Operational log, an Event ID 1 record was observed.

The inspected event contained:

| Field | Observed Value |
|---|---|
| Event ID | 1 |
| Event Type | Process Creation |
| Process Name | `mmc.exe` |
| Process Image | `C:\Windows\System32\mmc.exe` |
| Parent Process | `services.exe` |
| User | `SYSTEM` |

This was a normal Windows administrative process creation observation.

Its presence confirmed that Sysmon was recording process creation activity in the local lab environment.

It was not identified as malicious.

### Screenshot Evidence

**Sysmon Event ID 1 — Process Creation**

![Sysmon Event ID 1 - Process Creation](screenshots/sysmon-setup/Screenshot%202026-12-14%20151353.png)

**Additional Event ID 1 Evidence**

![Additional Sysmon Process Creation Evidence](screenshots/sysmon-setup/Screenshot%202026-12-14%20151431.png)

---

## 7. Local Sysmon Event Distribution

During a later examination, the local Sysmon Operational log was checked for event distribution.

The observed Event ID counts were:

| Event ID | Description | Observed Count |
|---|---|---:|
| 1 | Process Creation | 3,162 |
| 4 | Sysmon Service State Change | 10 |
| 5 | Process Terminated | 2,325 |
| 16 | Sysmon Configuration Change | 1 |

These figures represent a snapshot from the local verification exercise.

The event distribution confirmed that the local Sysmon Operational log contained process creation and termination records, along with service and configuration events.

Event IDs 3 and 10 were not established as observed findings during this verification.

**Interpretation:**

Process creation and termination events represented the majority of the observed local Sysmon activity.

These records can provide useful context when investigating process lifecycles and endpoint behaviour.

The counts should not be interpreted as counts of malicious activity.

---

## 8. Sysmon and Splunk Integration

Sysmon was configured as one of the Windows event channels collected by Splunk Universal Forwarder.

The relevant input configuration was:

```ini
[WinEventLog://Microsoft-Windows-Sysmon/Operational]
disabled = 0
index = windows_lab
renderXml = 1
```

This configuration enables the input and specifies the `windows_lab` index as the intended destination.

### Ingestion Verification

The relevant Splunk ingestion check was performed using:

```spl
index=windows_lab earliest=-24h
| stats count by sourcetype source host
```

Windows Security and PowerShell Operational events appeared in the ingestion results.

However, a Sysmon sourcetype did not appear in the relevant results.

### Integration Status

| Activity | Status |
|---|---|
| Sysmon installation | Completed |
| Sysmon service verification | Completed |
| Sysmon Operational log inspection | Completed |
| Local Event ID 1 verification | Completed |
| Local Event ID distribution check | Completed |
| Sysmon Forwarder input configuration | Completed |
| Sysmon event ingestion into Splunk | Not confirmed |

**Important distinction:**

Local Sysmon event generation and successful Splunk ingestion are two separate checks.

The local events confirmed that Sysmon was recording endpoint activity. They did not establish that the same events were successfully reaching Splunk.

Further troubleshooting is required before claiming full Sysmon integration.

---

## 9. SOC Relevance

Sysmon provides detailed endpoint telemetry that can support security operations and incident response.

### Process Execution Monitoring

Event ID 1 can help analysts investigate:

- Unexpected process execution.
- Unusual executable paths.
- Suspicious parent-child relationships.
- Processes running under unexpected accounts.

### Network Activity Monitoring

Event ID 3 can help examine network connections initiated by processes when the relevant telemetry is enabled.

### Process Access Monitoring

Event ID 10 can support investigations into unusual process interactions.

### Monitoring Service Integrity

Event IDs 4 and 16 can provide information about Sysmon service state and configuration changes.

### Process Lifecycle Investigation

Event IDs 1 and 5 can help establish when processes were created and terminated.

Sysmon events should be correlated with Windows Security, PowerShell and other available telemetry when investigating suspicious behaviour.

---

## 10. Current Progress

| Activity | Status | Notes |
|---|---|---|
| Sysmon package downloaded and extracted | Completed | Package prepared |
| Sysmon installation | Completed | Installed on Windows Server |
| Sysmon service verification | Completed | Service found running |
| Sysmon Operational log inspection | Completed | Local events present |
| Event ID 1 process creation verification | Completed | `mmc.exe` observed |
| Event ID distribution examination | Completed | Local event counts recorded |
| Event ID 3 network connection analysis | Pending | Not verified |
| Event ID 10 process access analysis | Pending | Not verified |
| Splunk Sysmon input configuration | Completed | Input configured |
| Sysmon ingestion into Splunk | Unverified | No Sysmon sourcetype in relevant results |
| Sysmon-based Splunk investigation | Pending | Requires confirmed ingestion |

---

## 11. Future Improvements

The following work remains relevant:

1. Troubleshoot the Sysmon input in Splunk Universal Forwarder.
2. Confirm that Sysmon Operational events are being received and indexed.
3. Examine additional Event ID 1 records and their parent-child relationships.
4. Investigate Event ID 3 when network connection events are available.
5. Investigate Event ID 10 when process access events are available.
6. Examine Sysmon configuration and filtering to understand which events should be generated.
7. Develop SPL searches for Sysmon process and network activity.
8. Correlate Sysmon events with Windows Security and PowerShell logs after successful ingestion.

---

## 12. Conclusion

Sysmon was successfully installed in the Windows Server lab environment.

The Sysmon service was verified as running, and the Sysmon Operational log was inspected.

Local Event ID 1 process creation activity was observed, including an event involving `mmc.exe`. A later local event distribution check also identified process creation, process termination, service state change and configuration change events.

The Sysmon Operational channel was configured as a Splunk Universal Forwarder input. However, successful ingestion into Splunk was not confirmed.

This exercise demonstrated the value of Sysmon for endpoint visibility while reinforcing the importance of separately validating local event generation, log collection and centralised SIEM ingestion.

---

## 13. References

- [Microsoft Sysinternals — Sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon)
- [Microsoft Learn — Sysmon Events](https://learn.microsoft.com/en-us/windows/security/operating-system-security/sysmon/sysmon-events)
- [Microsoft Learn — Windows Event Logging](https://learn.microsoft.com/en-us/windows/win32/wes/windows-event-log)
