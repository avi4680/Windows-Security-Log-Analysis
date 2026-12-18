# Windows Security, PowerShell and Sysmon Event ID Reference

## 1. Purpose

This document provides a reference to important Windows Security, PowerShell and Sysmon Event IDs used in the Windows Security Log Analysis and Threat Detection project.

These events help security analysts examine authentication activity, process execution, PowerShell activity and endpoint behaviour during security investigations.

The reference also distinguishes between events that were verified during the lab and those included for future investigation.

---

## 2. Windows Security Events

**Log Source:** Event Viewer → Windows Logs → Security

Windows Security logs record authentication activity and other security-related operations.

| Event ID | Event | Investigation Relevance |
|---|---|---|
| 4624 | Successful Logon | Identifies successful account logons. |
| 4625 | Failed Logon | Identifies unsuccessful authentication attempts. |
| 4688 | A New Process Has Been Created | Records process creation activity. |
| 4776 | Credential Validation | Records NTLM credential validation activity. |

### Event ID 4624 — Successful Logon

Records the creation of a successful logon session on the system being accessed.

**Useful fields:**

- TargetUserName
- TargetDomainName
- LogonType
- IpAddress
- WorkstationName
- TargetLogonId
- TimeCreated

**Common Logon Types**

| Logon Type | Description |
|---|---|
| 2 | Interactive |
| 3 | Network |
| 4 | Batch |
| 5 | Service |
| 7 | Unlock |
| 8 | NetworkCleartext |
| 9 | NewCredentials |
| 10 | RemoteInteractive |
| 11 | CachedInteractive |

**Lab observation:**

A successful Event ID 4624 with Logon Type 10 was identified for the `lab_rdp` account.

The source IP was `192.168.56.1`, and the target was the Windows Server lab machine.

Other successful events with Logon Types 3 and 7 were also observed.

**Investigation relevance:**

Event ID 4624 can help identify successful access, examine remote logons and establish a timeline of account activity.

A username match alone does not prove that multiple logon events belong to the same session. Logon IDs and surrounding event information should also be considered.

### Event ID 4625 — Failed Logon

Records an unsuccessful logon attempt.

**Useful fields:**

- TargetUserName
- TargetDomainName
- LogonType
- IpAddress
- Status
- SubStatus
- FailureReason
- AuthenticationPackageName
- TimeCreated

**Lab observation:**

Two controlled failed authentication events associated with `lab_rdp` were identified.

| Field | Observed Value |
|---|---|
| Event ID | 4625 |
| Account | `lab_rdp` |
| Source IP | `192.168.56.1` |
| Logon Type | 3 |
| Authentication Package | NTLM |
| Status | `0xc000006d` |
| SubStatus | `0xc000006a` |

The status indicates an authentication failure, while the substatus identifies an incorrect password.

The attempts were generated through the RDP client workflow but recorded by Windows as Logon Type 3.

They should not be described as failed Logon Type 10 events.

**Investigation relevance:**

Event ID 4625 can help identify repeated authentication failures, incorrect credentials and potentially suspicious access patterns.

A failed logon alone does not confirm a brute-force attack. Analysts should examine frequency, account context, source information and related events.

### Event ID 4688 — A New Process Has Been Created

Records process creation activity on a Windows system.

**Useful fields:**

- SubjectUserName
- NewProcessName
- ProcessId
- ParentProcessName
- CommandLine, when available
- TimeCreated

**Lab observation:**

Process creation activity associated with `lab_rdp` was examined.

Observed processes included:

| Process | Parent Process | Activity |
|---|---|---|
| `cmd.exe` | `explorer.exe` | Command Prompt launched |
| `conhost.exe` | `cmd.exe` | Console host process |
| `whoami.exe` | `cmd.exe` | User identity inspection |
| `hostname.exe` | `cmd.exe` | Hostname inspection |
| `ipconfig.exe` | `cmd.exe` | Network configuration inspection |

The command-line fields were not populated in the process records examined during this investigation.

**Investigation relevance:**

Event ID 4688 helps analysts examine executable activity, parent-child process relationships and the account associated with process creation.

### Event ID 4776 — Credential Validation

Records credential validation activity using NTLM authentication.

**Useful information:**

- Account Name
- Source Workstation
- Error Code
- TimeCreated

**Investigation relevance:**

Event ID 4776 can help investigate NTLM authentication, including successful and unsuccessful credential validation.

It is particularly useful when examining authentication activity involving domain accounts and the authoritative system validating those credentials.

**Lab status:** Credential Validation auditing was enabled, but Event ID 4776 was not established as an observed finding in the controlled RDP investigation.

---

## 3. PowerShell Events

**Log Source:** Applications and Services Logs → Microsoft → Windows → PowerShell → Operational

PowerShell Operational logs provide visibility into PowerShell activity.

| Event ID | Event | Investigation Relevance |
|---|---|---|
| 4103 | Module Logging | Records PowerShell module activity. |
| 4104 | Script Block Logging | Records processed PowerShell script-block content. |

### Event ID 4103 — Module Logging

Records details about PowerShell module activity when Module Logging is enabled.

It can help analysts understand module-related command execution and investigate PowerShell activity.

**Investigation relevance:**

Useful when examining which modules and commands were involved in PowerShell operations.

### Event ID 4104 — Script Block Logging

Records script-block content processed by the PowerShell engine when Script Block Logging is enabled.

**Investigation relevance:**

Can help analysts examine PowerShell commands and scripts that may require further investigation.

For example, analysts can review script content for unusual execution behaviour, suspicious commands or potentially harmful operations.

**Important:** PowerShell logging does not automatically indicate malicious activity. Script content and execution context must be examined.

### Lab Verification

PowerShell logging configuration and Event IDs 4103 and 4104 were verified during the earlier logging exercises.

PowerShell Operational events were also successfully forwarded to the `windows_lab` index in Splunk.

---

## 4. Sysmon Events

**Log Source:** Applications and Services Logs → Microsoft → Windows → Sysmon → Operational

Sysmon provides additional endpoint telemetry that can support detailed system activity investigations.

Unlike standard Windows Security logging, Sysmon provides additional process and system activity information depending on its configuration.

| Event ID | Event | Investigation Relevance |
|---|---|---|
| 1 | Process Creation | Records newly created processes and execution details. |
| 3 | Network Connection | Records network connections associated with processes. |
| 4 | Sysmon Service State Change | Records Sysmon service state changes. |
| 5 | Process Terminated | Records process termination. |
| 10 | Process Access | Records one process accessing another process. |
| 16 | Sysmon Configuration Change | Records Sysmon configuration changes. |

### Event ID 1 — Process Creation

Records process creation activity.

**Useful fields:**

- Image
- CommandLine
- User
- ProcessId
- ParentImage
- ParentProcessId
- ProcessGuid
- ParentProcessGuid
- TimeCreated

**Investigation relevance:**

Can help reconstruct process execution chains and identify unusual executable activity.

### Event ID 3 — Network Connection

Records network connection activity associated with processes when enabled in the Sysmon configuration.

**Useful fields:**

- Image
- SourceIp
- SourcePort
- DestinationIp
- DestinationPort
- Protocol
- TimeCreated

**Investigation relevance:**

Can help examine network connections made by processes and identify unexpected communication patterns.

### Event ID 4 — Sysmon Service State Change

Records changes in the Sysmon service state.

**Investigation relevance:**

Can help analysts understand when the monitoring service starts or stops.

### Event ID 5 — Process Terminated

Records process termination activity.

**Investigation relevance:**

Can help complete process timelines and examine when a process stopped running.

### Event ID 10 — Process Access

Records when one process accesses another process.

**Investigation relevance:**

Can help investigate suspicious process interactions, including potential credential-access behaviour.

This event can generate significant logging volume, so appropriate filtering may be necessary.

### Event ID 16 — Sysmon Configuration Change

Records Sysmon configuration changes.

**Investigation relevance:**

Can help identify changes to endpoint monitoring configuration.

### Lab Verification

The following Sysmon event IDs were observed locally during the lab:

| Event ID | Description | Local Verification |
|---|---|---|
| 1 | Process Creation | Observed |
| 4 | Sysmon Service State Change | Observed |
| 5 | Process Terminated | Observed |
| 16 | Sysmon Configuration Change | Observed |
| 3 | Network Connection | Not verified |
| 10 | Process Access | Not verified |

An earlier Sysmon examination also identified an Event ID 1 record involving:

| Field | Observed Value |
|---|---|
| Process | `mmc.exe` |
| Parent Process | `services.exe` |
| User | `SYSTEM` |

This was a benign process creation observation.

**Important ingestion limitation:**

Sysmon was installed and generating events in the local Operational log. Its input was also configured in Splunk Universal Forwarder.

However, Sysmon events did not appear in the relevant Splunk ingestion results during the integration exercise.

Therefore, local Sysmon event generation was verified, but Sysmon ingestion into Splunk remains unconfirmed.

---

## 5. Windows Security and Sysmon: Important Difference

Windows Security Event ID 4688 and Sysmon Event ID 1 both provide process creation information, but they are separate event sources.

| Feature | Windows Event ID 4688 | Sysmon Event ID 1 |
|---|---|---|
| Log Source | Windows Security | Sysmon Operational |
| Purpose | Process creation auditing | Detailed process creation telemetry |
| Executable Information | Available | Available |
| Parent Process | Available | Available |
| Command Line | Available when configured and populated | Available according to Sysmon event data |
| Process GUID | Not a standard 4688 field | Available |
| Investigation Use | Windows audit and process activity review | Detailed endpoint process investigation |

Using both sources can provide complementary information during endpoint investigations.

However, the availability of fields depends on the event version, system configuration and collection settings.

---

## 6. Investigation Approach

When examining Windows security and endpoint events, analysts should consider the following:

1. **Timestamp:** When did the event occur?
2. **Account or process:** Which account or executable was involved?
3. **Source information:** Where did the activity originate, when available?
4. **Event details:** What action was recorded?
5. **Related activity:** Were there relevant events before or after it?
6. **Session information:** Can events be associated using Logon IDs or other identifiers?
7. **Context:** Is the activity expected for the system and user?

Correlating related events helps build a clearer picture of system activity and identify behaviour that requires further investigation.

A single event should not be treated as conclusive evidence of malicious activity without supporting context.

---

## 7. Current Verification Status

The following table distinguishes between locally observed events, events successfully forwarded to Splunk and events that remain unverified.

| Event IDs | Source | Verification Status |
|---|---|---|
| 4624, 4625 | Windows Security | Studied, tested and examined in Splunk |
| 4688 | Windows Security | Examined in Splunk |
| 4776 | Windows Security | Audit policy enabled; not confirmed as an observed finding |
| 4103, 4104 | PowerShell Operational | Verified during PowerShell logging exercises |
| 1, 4, 5, 16 | Sysmon Operational | Observed locally |
| 3, 10 | Sysmon Operational | Not verified |
| Sysmon ingestion | Splunk | Not confirmed |

Windows Security and PowerShell Operational event ingestion was verified in Splunk.

Sysmon local event generation was verified, but its forwarding to Splunk remains unconfirmed.

---

## 8. Conclusion

This reference documents important Windows Security, PowerShell and Sysmon Event IDs relevant to the Windows Security Log Analysis and Threat Detection project.

The lab covered authentication analysis using Windows Security Event IDs 4624 and 4625, process creation analysis using Event ID 4688, PowerShell logging through Event IDs 4103 and 4104, and local Sysmon event verification.

The controlled RDP investigation demonstrated how event details such as account names, logon types, source addresses, status codes and timestamps can support an evidence-based investigation.

Further work includes verifying Sysmon ingestion into Splunk, investigating additional Sysmon event types and improving event correlation.

---

## 9. References

### Microsoft Windows Security Auditing

- [Event ID 4624 — An account was successfully logged on](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4624)
- [Event ID 4625 — An account failed to log on](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4625)
- [Event ID 4688 — A new process has been created](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4688)
- [Event ID 4776 — The computer attempted to validate the credentials for an account](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4776)

### Microsoft PowerShell

- [PowerShell Logging on Windows](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_logging_windows)

### Microsoft Sysinternals

- [Sysmon Documentation](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon)
- [Sysmon Events](https://learn.microsoft.com/en-us/windows/security/operating-system-security/sysmon/sysmon-events)
