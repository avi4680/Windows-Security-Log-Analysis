# Environment Setup

## 1. Overview

This document describes the lab environment used for the **Windows Security Log Analysis & Threat Detection** project.

The lab was designed to generate, collect, centralise and investigate Windows security and endpoint events in a controlled virtual environment.

The environment uses Windows Server 2022 as the primary endpoint and Splunk Enterprise as the central log analysis platform. Splunk Universal Forwarder is used to forward selected Windows event logs from the server to Splunk.

The lab supports investigation activities involving:

- Windows authentication events.
- PowerShell activity.
- Process creation.
- Remote Desktop Protocol (RDP) authentication.
- Centralised event collection and analysis.

All testing was performed in a controlled virtual environment.

---

## 2. Lab Architecture

The environment consists of two primary Windows systems connected through a VirtualBox Host-only network.

| Component | Role | Configuration |
|---|---|---|
| Main Windows Machine | Splunk Enterprise and log receiver | `192.168.56.1` |
| Windows Server 2022 VM | Endpoint and log source | `192.168.56.101` |
| Splunk Universal Forwarder | Log collection and forwarding | Installed on Windows Server |
| Splunk Enterprise | Centralised log analysis | Running on main Windows machine |
| VirtualBox Network | Communication between systems | Host-only |
| Splunk Receiving Port | Forwarded event collection | TCP 9997 |
| RDP Port | Remote desktop access | TCP 3389 |

The Windows Server VM also has a separate NAT network adapter. The Host-only adapter is used for communication between the server and the main Windows machine.

### Data Flow

```text
+--------------------------------------+
|       Windows Server 2022 VM         |
|                                      |
|  Windows Security Logs               |
|  PowerShell Operational Logs         |
|  Sysmon Operational Logs             |
|                                      |
|  Splunk Universal Forwarder          |
+------------------+-------------------+
                   |
                   | TCP 9997
                   |
                   v
+--------------------------------------+
|       Main Windows Machine           |
|                                      |
|         Splunk Enterprise            |
|                                      |
|       Index: windows_lab             |
+------------------+-------------------+
                   |
                   v
+--------------------------------------+
|         Splunk Search                |
|                                      |
|  Authentication Analysis             |
|  Process Investigation                |
|  Event Correlation                    |
+--------------------------------------+
```

---

## 3. Windows Server Environment

The primary endpoint used for security log generation and collection was Windows Server 2022.

| Component | Details |
|---|---|
| Operating System | Windows Server 2022 Standard Evaluation |
| Installation Type | Desktop Experience |
| Build | 20348 |
| PowerShell | Windows PowerShell 5.1 |
| Log Monitoring | Windows Event Viewer |
| Endpoint Monitoring | Sysmon |
| Log Forwarding | Splunk Universal Forwarder |

Windows Server was used to generate controlled authentication activity, execute basic system commands and produce Windows event records for investigation.

---

## 4. Tools Used

### 4.1 Windows Event Viewer

Windows Event Viewer was used to inspect locally generated Windows event records.

The primary channels examined included:

- Windows Security
- Microsoft-Windows-PowerShell/Operational
- Microsoft-Windows-Sysmon/Operational

Security events were used to investigate authentication and process creation activity.

### 4.2 PowerShell

PowerShell was used for system configuration, auditing and event verification.

It was also used to execute basic system inspection commands during the controlled RDP exercise.

Examples included:

```powershell
whoami
hostname
ipconfig
```

### 4.3 Sysmon

Microsoft Sysinternals Sysmon was installed on the Windows Server VM to provide additional system activity monitoring.

The local Sysmon Operational log contained events including:

| Event ID | Description |
|---|---|
| 1 | Process Creation |
| 4 | Sysmon Service State Change |
| 5 | Process Termination |
| 16 | Sysmon Configuration Change |

Sysmon was verified locally and its service was running.

**Status:** Local Sysmon event generation was verified. Forwarding Sysmon events to Splunk was configured but successful ingestion was not confirmed.

### 4.4 Splunk Universal Forwarder

Splunk Universal Forwarder was installed on Windows Server to collect and forward selected Windows event channels.

The Forwarder was configured to send data to Splunk Enterprise on the main Windows machine.

### 4.5 Splunk Enterprise

Splunk Enterprise was installed on the main Windows machine.

The Splunk web interface was accessed locally at:

```text
http://localhost:8000
```

A dedicated index named `windows_lab` was created for the forwarded Windows Server lab events.

---

## 5. Network Configuration

The lab used a VirtualBox Host-only network.

| Setting | Value |
|---|---|
| Network Type | Host-only |
| Main Windows Machine | `192.168.56.1` |
| Windows Server VM | `192.168.56.101` |
| Subnet Mask | `255.255.255.0` |
| RDP Port | 3389 |
| Splunk Receiving Port | 9997 |

### Connectivity Verification

The Splunk receiving port was tested from Windows Server using:

```powershell
Test-NetConnection -ComputerName 192.168.56.1 -Port 9997
```

The connection test returned:

```text
TcpTestSucceeded : True
```

This confirmed that the Windows Server could establish a TCP connection to the Splunk receiving port.

---

## 6. Windows Logging Configuration

Several Windows logging sources were enabled or configured for the investigation.

### 6.1 Windows Security Auditing

The following audit subcategories were configured:

```powershell
auditpol /set /subcategory:"Logon" /success:enable /failure:enable

auditpol /set /subcategory:"Credential Validation" /success:enable /failure:enable

auditpol /set /subcategory:"Process Creation" /success:enable
```

These settings support the collection of authentication and process creation events.

Important event IDs include:

| Event ID | Description |
|---|---|
| 4624 | Successful Logon |
| 4625 | Failed Logon |
| 4688 | A New Process Has Been Created |
| 4776 | Credential Validation |

Event ID 4776 is relevant to credential validation monitoring, but its presence was not established as part of the controlled RDP findings.

### 6.2 Process Command-Line Auditing

The following registry configuration was applied to enable command-line inclusion in applicable process creation events:

```powershell
reg add "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System\Audit" /v ProcessCreationIncludeCmdLine_Enabled /t REG_DWORD /d 1 /f
```

Registry path:

```text
HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System\Audit
```

Value:

```text
ProcessCreationIncludeCmdLine_Enabled = 1
```

Although the setting was enabled, command-line fields were not populated in the process records examined during the RDP investigation.

### 6.3 PowerShell Logging

PowerShell-related logging settings were configured through Group Policy.

The documented settings included:

- Module Logging
- Script Block Logging
- Script Execution

PowerShell Operational events were subsequently collected through Splunk Universal Forwarder.

---

## 7. Splunk Universal Forwarder Configuration

The Universal Forwarder was configured to collect the following Windows event channels:

```ini
[WinEventLog://Security]
disabled = 0
index = windows_lab
renderXml = 1

[WinEventLog://Microsoft-Windows-PowerShell/Operational]
disabled = 0
index = windows_lab
renderXml = 1

[WinEventLog://Microsoft-Windows-Sysmon/Operational]
disabled = 0
index = windows_lab
renderXml = 1
```

The Forwarder was configured to send the collected events to the Splunk Enterprise receiver at:

```text
192.168.56.1:9997
```

The receiving port was enabled in Splunk Enterprise.

The Forwarder service was also checked and manually started after it was found stopped during a restart.

Example service commands:

```powershell
Get-Service SplunkForwarder
```

```powershell
Start-Service SplunkForwarder
```

The integration details and troubleshooting notes are documented separately in [splunk-integration.md](splunk-integration.md).

---

## 8. RDP Lab Configuration

A controlled RDP authentication exercise was conducted using Windows Server 2022.

A dedicated local account named `lab_rdp` was created as a non-administrator account and added to the Remote Desktop Users group.

The main Windows machine was used as the RDP client.

Connection details:

| Setting | Value |
|---|---|
| RDP Target | `192.168.56.101` |
| RDP Port | 3389 |
| Test Account | `lab_rdp` |
| Client IP | `192.168.56.1` |

The exercise generated controlled failed authentication attempts and a successful RemoteInteractive logon.

Basic commands such as `whoami`, `hostname` and `ipconfig` were executed inside the remote session to generate process creation activity.

No destructive activity or actual system compromise was performed.

The investigation results are documented in [rdp-incident-investigation.md](rdp-incident-investigation.md).

---

## 9. Current Setup and Verification Status

The following table reflects the status of the environment after the controlled RDP and Splunk integration exercises.

| Task | Status | Notes |
|---|---|---|
| Windows Server VM setup | Completed | Windows Server 2022 |
| VirtualBox Host-only networking | Completed | Host and server communication verified |
| Windows Security auditing | Completed | Relevant audit policies enabled |
| PowerShell logging configuration | Completed | PowerShell Operational events collected |
| Windows Security event verification | Completed | Authentication and process events examined |
| Sysmon installation | Completed | Local service and event generation verified |
| Splunk Enterprise installation | Completed | Running on main Windows machine |
| Splunk receiving port | Completed | TCP 9997 enabled and listening |
| Universal Forwarder installation | Completed | Installed on Windows Server |
| Windows Security forwarding | Verified | Events indexed in `windows_lab` |
| PowerShell forwarding | Verified | Events indexed in `windows_lab` |
| Sysmon forwarding | Unverified | Configured, but ingestion not confirmed |
| Controlled RDP authentication exercise | Completed | Failed and successful logon records examined |
| Process creation investigation | Completed | Event ID 4688 examined |
| Complete process-to-session correlation | Pending | Exact Logon ID mapping not established |

### Ingestion Verification

The following search was used to inspect indexed data:

```spl
index=windows_lab earliest=-24h
| stats count by sourcetype source host
```

Two separate ingestion checks produced these snapshots:

| Check | Windows Security | PowerShell Operational | Total |
|---|---:|---:|---:|
| Initial check | 101 | 32 | 133 |
| Later check | 321 | 38 | 359 |

These values represent results from separate search windows and are not permanent totals.

No Sysmon sourcetype appeared in the relevant ingestion results.

---

## 10. Evidence and Screenshots

Screenshots documenting the lab setup, logging configuration and investigation are maintained in the `screenshots/` directory.

Current screenshot folders include:

```text
screenshots/
├── powershell-logging/
├── splunk-analysis/
├── sysmon-setup/
└── windows-security-logs/
```

These folders contain evidence related to the configuration and analysis stages.

The RDP investigation screenshots are currently stored under `screenshots/splunk-analysis/`. Screenshot naming and organisation can be improved in a later cleanup.

---

## 11. Security and GRC Relevance

The environment demonstrates several practical concepts relevant to security monitoring and governance.

### Centralised Logging

Windows event logs are forwarded to a central SIEM for searching and investigation.

### Audit Logging

Windows Security auditing records authentication and process activity that can support incident investigation and audit review.

### Monitoring Coverage

Different event channels provide different types of endpoint visibility. Configuring an event source is not sufficient by itself; successful ingestion must also be verified.

### Remote Access Monitoring

RDP authentication events can help identify successful and unsuccessful remote access activity.

### Evidence-Based Investigation

Event timestamps, account names, source addresses, logon types and process details provide context for investigation findings.

The lab also demonstrates why limitations and unverified controls should be documented rather than treated as completed.

---

## 12. Future Improvements

The following improvements remain relevant:

- Confirm successful Sysmon event ingestion into Splunk.
- Review and clean up the Forwarder's older NAT destination.
- Complete process-to-session correlation using Logon IDs.
- Develop reusable SPL searches for authentication monitoring.
- Create detection searches for repeated failed authentication.
- Improve screenshot naming and folder organisation.
- Review log retention and access controls.
- Document the final validated configuration.

---

## 13. Conclusion

The lab environment was established using Windows Server 2022, Windows Security auditing, PowerShell logging, Sysmon, Splunk Universal Forwarder and Splunk Enterprise.

Windows Security and PowerShell Operational events were successfully forwarded to the dedicated `windows_lab` index and used in a controlled RDP authentication and process investigation.

Sysmon was installed and generating local events, but its successful ingestion into Splunk remains unverified.

The environment provides a practical foundation for learning Windows event analysis, SIEM-based investigation, authentication monitoring and endpoint security logging.
