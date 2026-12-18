# Splunk Enterprise Integration with Windows Server

## 1. Overview

This document describes the integration of a Windows Server 2022 virtual machine with Splunk Enterprise using Splunk Universal Forwarder.

The purpose of the integration was to collect Windows event logs from the server and make them searchable in Splunk for security monitoring and investigation.

The lab focused on collecting:

- Windows Security events
- Windows PowerShell Operational events
- Windows Sysmon Operational events

The collected logs were intended to support authentication monitoring, process activity investigation and endpoint security analysis.

**SIEM:** Splunk Enterprise  
**Log Collection Agent:** Splunk Universal Forwarder  
**Target System:** Windows Server 2022  
**Receiving Port:** TCP 9997  
**Dedicated Splunk Index:** `windows_lab`

---

## 2. Lab Architecture

The integration used two Windows systems connected through a VirtualBox Host-only network.

| Component | Role | IP Address |
|---|---|---|
| Main Windows Machine | Splunk Enterprise and log receiver | `192.168.56.1` |
| Windows Server 2022 VM | Log source and Universal Forwarder | `192.168.56.101` |

### Data Flow

```text
+--------------------------------------+
|       Windows Server 2022 VM         |
|                                      |
|  Windows Security Event Log          |
|  PowerShell Operational Log          |
|  Sysmon Operational Log               |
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
|       Receiving Port: 9997           |
|                                      |
|       Index: windows_lab             |
+--------------------------------------+
                   |
                   v
+--------------------------------------+
|          Splunk Search              |
|                                      |
|  Authentication Investigation        |
|  Process Creation Analysis            |
|  Windows Event Monitoring             |
+--------------------------------------+
```

The Windows Server acted as the log source, while the main Windows machine received and indexed the forwarded events.

---

## 3. Network Configuration

The lab used a Host-only network to allow communication between the host and the Windows Server VM.

| Setting | Value |
|---|---|
| Network Type | VirtualBox Host-only |
| Host IP | `192.168.56.1` |
| Windows Server IP | `192.168.56.101` |
| Subnet Mask | `255.255.255.0` |
| Splunk Receiving Port | `9997` |
| RDP Port | `3389` |

The Windows Server also had a separate NAT network adapter. The Host-only adapter was used for communication with the main Windows machine.

### Connectivity Verification

From the Windows Server, the receiving port can be tested using PowerShell:

```powershell
Test-NetConnection -ComputerName 192.168.56.1 -Port 9997
```

A successful connection should show:

```text
TcpTestSucceeded : True
```

This verifies that the server can establish a TCP connection to the configured Splunk receiving port.

---

## 4. Configuring Splunk Enterprise

Splunk Enterprise was running on the main Windows machine.

The web interface was accessed at:

```text
http://localhost:8000
```

### 4.1 Enable Receiving on Port 9997

The Splunk receiving configuration was enabled on TCP port `9997`.

This allows Splunk Enterprise to accept incoming data from Universal Forwarders.

The receiving port was verified as listening on the main Windows machine.

Example PowerShell verification:

```powershell
Get-NetTCPConnection -LocalPort 9997 -State Listen
```

The receiving service was configured to listen on:

```text
TCP 9997
```

### 4.2 Windows Firewall Configuration

The Windows Firewall on the main machine was configured to permit the Windows Server to reach the Splunk receiving port.

The intended connection was:

```text
Source:      192.168.56.101
Destination: 192.168.56.1
Port:        TCP 9997
```

The firewall configuration allowed the Windows Server to connect to the receiver.

Restricting the rule to the lab network or expected source address is preferable to exposing the receiving port unnecessarily.

---

## 5. Creating a Dedicated Splunk Index

A separate index named `windows_lab` was created in Splunk Enterprise.

The index was used to separate the Windows Server lab data from the previously imported public EVTX sample dataset.

### Purpose of a Dedicated Index

A separate index helps with:

- Organising data from the lab environment.
- Simplifying investigation searches.
- Keeping lab-generated events separate from sample datasets.
- Applying data retention settings independently.
- Improving the clarity of investigation queries.

The Windows Forwarder inputs were configured to send the selected event channels to this index.

---

## 6. Configuring Splunk Universal Forwarder

Splunk Universal Forwarder was installed on the Windows Server VM.

Its role was to collect configured Windows event logs and forward them to Splunk Enterprise.

### 6.1 Configure the Receiving Destination

The Forwarder must know the receiving Splunk Enterprise host and port.

The intended destination for this lab was:

```text
192.168.56.1:9997
```

A clean example of an `outputs.conf` configuration is:

```ini
[tcpout]
defaultGroup = splunk-indexer

[tcpout:splunk-indexer]
server = 192.168.56.1:9997
```

This is an example configuration for reproducing the lab. It should not be treated as a verified copy of the complete configuration used during the investigation.

**Configuration note:** During the lab, the earlier NAT destination `10.0.2.2:9997` was also present in the Forwarder's configuration at one point. The correct Host-only destination was subsequently added. Removal of the earlier destination was not verified, so the final forwarding configuration should be reviewed before reusing this setup.

### 6.2 Configure Windows Event Log Inputs

The Forwarder's `inputs.conf` file was configured to collect three Windows event channels.

Configuration used in the lab:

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

### Input Explanation

| Configuration | Purpose |
|---|---|
| `WinEventLog://Security` | Collects Windows Security events |
| `WinEventLog://Microsoft-Windows-PowerShell/Operational` | Collects PowerShell Operational events |
| `WinEventLog://Microsoft-Windows-Sysmon/Operational` | Configures collection of Sysmon Operational events |
| `disabled = 0` | Enables the input |
| `index = windows_lab` | Sends collected events to the dedicated index |
| `renderXml = 1` | Collects Windows events in XML format |

XML event rendering preserves Windows event fields and structure, which can be useful when extracting event information in Splunk.

---

## 7. Restarting and Verifying the Forwarder

After changing the Forwarder configuration, the service needs to be running so that the collection and forwarding configuration can take effect.

### 7.1 Check the Forwarder Service

Run PowerShell as Administrator on the Windows Server:

```powershell
Get-Service SplunkForwarder
```

The expected running state is:

```text
Status : Running
```

### 7.2 Start the Service

During the lab, the Forwarder service was found stopped after a restart and was manually started.

Command used to start it:

```powershell
Start-Service SplunkForwarder
```

To restart the service after subsequent configuration changes:

```powershell
Restart-Service SplunkForwarder
```

Verify its status again:

```powershell
Get-Service SplunkForwarder
```

### 7.3 Verify Network Connectivity

From the Windows Server:

```powershell
Test-NetConnection -ComputerName 192.168.56.1 -Port 9997
```

A successful TCP test confirms that the destination is reachable.

Network connectivity alone does not prove that Windows events are being successfully indexed. Ingestion must also be verified through Splunk searches.

---

## 8. Verifying Log Ingestion in Splunk

After configuring the receiver, Forwarder and event inputs, searches were executed to check whether the events appeared in Splunk.

The following search was used:

```spl
index=windows_lab earliest=-24h
| stats count by sourcetype source host
```

This query provides a breakdown of indexed events by:

- Sourcetype
- Source
- Host

### 8.1 Initial Ingestion Check

An initial ingestion check returned 133 events in the selected search window.

| Data Type | Event Count |
|---|---:|
| Windows Security | 101 |
| PowerShell Operational | 32 |
| Total | 133 |

This confirmed that Windows Security and PowerShell Operational events were reaching Splunk.

### 8.2 Subsequent Ingestion Check

A later search returned 359 events in its selected search window.

| Data Type | Event Count |
|---|---:|
| Windows Security | 321 |
| PowerShell Operational | 38 |
| Total | 359 |

These figures are snapshots from separate ingestion checks. The counts depend on the selected time range and should not be treated as permanent dataset totals.

### 8.3 Ingestion Status

| Event Source | Configuration Status | Ingestion Status |
|---|---|---|
| Windows Security | Configured | Verified |
| PowerShell Operational | Configured | Verified |
| Sysmon Operational | Configured | Not confirmed |

Although the Sysmon input was configured and Sysmon was generating events locally, a Sysmon sourcetype was not observed in the relevant Splunk ingestion results.

Therefore, Sysmon forwarding should be treated as unverified rather than successfully integrated.

---

## 9. Searching Windows Security Events

After successful ingestion, Windows Security events could be searched using the dedicated index.

### 9.1 Search All Security Events

```spl
index=windows_lab sourcetype="XmlWinEventLog:Security"
| stats count by host
```

This provides an overview of Windows Security events available in the index.

### 9.2 Search Authentication Events

Windows Event IDs 4624 and 4625 can be used to examine successful and failed logons.

```spl
index=windows_lab
| rex "<EventID>(?<EventCode>\d+)</EventID>"
| search EventCode=4624 OR EventCode=4625
| table _time host source sourcetype _raw
| sort 0 _time
```

### 9.3 Count Authentication Events

```spl
index=windows_lab
| rex "<EventID>(?<EventCode>\d+)</EventID>"
| search EventCode=4624 OR EventCode=4625
| stats count by EventCode
```

This helps identify the number of successful and failed logon records in the selected time range.

---

## 10. Searching PowerShell Operational Events

PowerShell Operational events were also forwarded to Splunk.

The following query can be used to inspect the available data:

```spl
index=windows_lab sourcetype="XmlWinEventLog:Microsoft-Windows-PowerShell/Operational"
| table _time host source sourcetype _raw
| sort 0 _time
```

PowerShell event collection can support investigations involving script execution and PowerShell activity.

The investigation used the PowerShell Operational channel as one of the configured data sources.

---

## 11. Troubleshooting Notes

Several configuration and service checks were relevant during the integration.

### 11.1 Forwarder Service Stopped

The Universal Forwarder service was found stopped during a restart.

The service was manually started using:

```powershell
Start-Service SplunkForwarder
```

The service status was subsequently checked to confirm it was running.

### 11.2 Incorrect Forwarding Destination

The earlier Forwarder configuration contained the NAT destination:

```text
10.0.2.2:9997
```

The intended Host-only destination was:

```text
192.168.56.1:9997
```

The correct destination was added.

The old destination was not verified as removed, so it should be reviewed when reproducing the setup.

### 11.3 Network or Firewall Connectivity

When forwarding does not work, verify the following:

1. The Splunk receiving port is enabled.
2. The receiver is listening on TCP port 9997.
3. The Windows Server can reach `192.168.56.1`.
4. The host firewall allows the required connection.
5. The Forwarder service is running.
6. The Forwarder destination matches the receiver address.

The following command checks the TCP connection:

```powershell
Test-NetConnection -ComputerName 192.168.56.1 -Port 9997
```

### 11.4 Events Not Appearing in the Index

If events are not visible in Splunk, review:

- Whether the correct Windows event channel is configured.
- Whether the input has `disabled = 0`.
- Whether the input specifies the intended index.
- Whether the Forwarder service is running.
- Whether the configured destination is correct.
- Whether the search time range includes the event timestamps.

A successful network connection does not guarantee successful event collection or indexing.

### 11.5 Sysmon Events Not Visible

Sysmon was installed and producing local events on the Windows Server.

However, Sysmon events did not appear in the relevant Splunk ingestion results during this lab.

Further troubleshooting of this input remains necessary.

---

## 12. Integration Results

The following table summarises the integration outcome.

| Component | Result |
|---|---|
| Splunk Enterprise | Running on main Windows machine |
| Receiving Port 9997 | Enabled and verified listening |
| Host Firewall | Configured to permit the lab connection |
| Windows Server Connectivity | Verified |
| Splunk Universal Forwarder | Installed and running after manual service start |
| Windows Security Input | Configured and ingestion verified |
| PowerShell Operational Input | Configured and ingestion verified |
| Sysmon Operational Input | Configured, ingestion unverified |
| Dedicated `windows_lab` Index | Created and used |
| Authentication Event Searches | Executed successfully |
| Process Creation Investigation | Executed using Windows Security events |

The integration provided usable Windows Security and PowerShell event data for the controlled RDP investigation.

---

## 13. Security and GRC Relevance

Centralised log collection is relevant to security monitoring, incident investigation and audit readiness.

The lab demonstrates several practical concepts:

### Centralised Logging

Forwarding endpoint logs to a central SIEM makes it possible to investigate activity without relying entirely on local event viewers.

### Monitoring Coverage

Different event channels provide different types of security information.

Security logs support authentication investigations, while PowerShell and Sysmon logs can provide additional endpoint activity context when successfully collected.

### Log Integrity and Availability

A monitoring setup depends on the reliable collection and availability of event data.

Service status, network connectivity, input configuration and ingestion verification are all relevant checks.

### Auditability

A dedicated index and structured investigation searches help organise evidence and make it easier to review the activity recorded during a defined period.

### Control Validation

Configuring an input is not the same as verifying that events are being collected.

Each configured data source should be tested and its ingestion status documented.

---

## 14. Limitations and Future Improvements

The following improvements remain relevant:

- Verify and clean up the old NAT forwarding destination.
- Troubleshoot and confirm Sysmon event ingestion.
- Review the completeness of Windows event collection.
- Develop reusable searches for authentication and process monitoring.
- Consider alerting for repeated failed logons.
- Review index retention and access controls.
- Document the final Forwarder configuration after validation.

This lab focused on establishing working Windows Security and PowerShell log collection. It was not a production SIEM deployment.

---

## 15. Conclusion

The integration connected a Windows Server 2022 virtual machine to Splunk Enterprise using Splunk Universal Forwarder.

The Forwarder was configured to collect Windows Security, PowerShell Operational and Sysmon Operational events.

Splunk Enterprise received Windows Security and PowerShell Operational data in the dedicated `windows_lab` index. Ingestion was verified through searches that displayed event counts by sourcetype, source and host.

The collected Windows Security events were then used in a controlled RDP authentication and process investigation.

Sysmon collection was configured but its successful ingestion was not confirmed.

This exercise demonstrated the practical steps involved in setting up centralised Windows event collection, verifying data ingestion and preparing endpoint logs for SIEM-based investigation.
