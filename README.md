# Windows Security Log Analysis & Threat Detection

**Project Status: In Progress**

A practical Windows security monitoring and investigation lab focused on Windows Security Events, PowerShell logging, Sysmon telemetry, Splunk SIEM integration, authentication monitoring, and endpoint activity analysis.

The project combines Windows event logging, controlled security testing, and SIEM-based investigation to understand how security analysts collect, examine, and correlate endpoint evidence.

---

## 1. Project Objectives

The primary objective is to develop practical skills in Windows security monitoring and security event investigation.

The project focuses on:

- Analysing Windows authentication events.
- Investigating successful and failed login attempts.
- Configuring Windows Security auditing.
- Monitoring PowerShell activity.
- Examining endpoint activity through Sysmon.
- Collecting Windows logs using Splunk Universal Forwarder.
- Searching and investigating events using Splunk Enterprise.
- Correlating authentication and process activity.
- Developing investigation timelines.
- Documenting security findings and potential detection opportunities.

## 2. Tools and Technologies

| Tool / Technology | Purpose |
|---|---|
| Windows Server 2022 | Lab environment and event generation |
| Windows Event Viewer | Inspect Windows Security and operational logs |
| PowerShell 5.1 | Configure auditing and inspect event records |
| Microsoft Sysmon | Endpoint activity monitoring |
| Group Policy Editor | Configure Windows and PowerShell logging |
| Splunk Enterprise | SIEM-based log searching and investigation |
| Splunk Universal Forwarder | Forward Windows events to Splunk |
| Kali Linux | Available for additional security testing; not required for the current RDP simulation |

## 3. Lab Architecture

The controlled investigation uses a Windows Server virtual machine connected to the main Windows machine through a VirtualBox Host-only network.

Splunk Enterprise runs on the main Windows machine, while Splunk Universal Forwarder collects logs from Windows Server.

### Network Configuration

| Component | Configuration |
|---|---|
| Target System | Windows Server 2022 |
| Target IP | `192.168.56.101` |
| Main Windows Host IP | `192.168.56.1` |
| Network Type | VirtualBox Host-only |
| RDP Port | `3389` |
| Splunk Receiving Port | `9997` |
| Splunk Index | `windows_lab` |

### Architecture

```text
             MAIN WINDOWS MACHINE
          ┌───────────────────────────┐
          │                           │
          │     Splunk Enterprise     │
          │                           │
          │       windows_lab         │
          │          Index            │
          │                           │
          └─────────────▲─────────────┘
                        │
                   TCP 9997
                        │
          ┌─────────────┴─────────────┐
          │                           │
          │     Windows Server 2022   │
          │                           │
          │   Windows Security Logs   │
          │   PowerShell Operational  │
          │   Sysmon Operational      │
          │                           │
          │   Splunk Universal        │
          │       Forwarder           │
          │                           │
          └───────────────────────────┘
```

## 4. Project Modules

### A. Windows Security Log Analysis

**Log Source:** Windows Logs → Security

Examined Windows authentication events to understand how successful and failed logon activity is recorded.

Events investigated:

| Event ID | Description |
|---|---|
| 4624 | Successful Logon |
| 4625 | Failed Logon |
| 4688 | Process Creation |
| 4776 | NTLM Credential Validation |

Activities performed:

- Configured successful and failed logon auditing.
- Configured process creation auditing.
- Enabled process command-line auditing.
- Generated controlled authentication activity.
- Examined failed and successful login events.
- Investigated account names, source addresses, logon types and failure status codes.
- Examined process creation events associated with the lab account.

**Status:** Configuration and controlled authentication investigation completed.

Documentation: [Windows Security Logging](windows-security-logging.md)

### B. PowerShell Logging and Event Verification

**Log Source:** Microsoft-Windows-PowerShell/Operational

Configured PowerShell logging policies to improve visibility into PowerShell activity.

Configuration included:

- Module Logging.
- Script Block Logging.
- Turn on Script Execution.

Verified event types:

| Event ID | Description |
|---|---|
| 4103 | Module Logging |
| 4104 | Script Block Logging |

Activities performed:

- Configured PowerShell logging through Group Policy.
- Executed test PowerShell commands.
- Examined PowerShell Operational events.
- Verified Event IDs 4103 and 4104.
- Configured PowerShell Operational log collection through Splunk Universal Forwarder.
- Confirmed PowerShell Operational events arriving in the `windows_lab` index.

**Status:** Initial logging configuration and event verification completed.

Documentation: [PowerShell Logging](powershell-logging.md)

### C. Sysmon Setup and Endpoint Monitoring

**Log Source:** Microsoft-Windows-Sysmon/Operational

Installed Microsoft Sysmon to provide additional visibility into Windows endpoint activity.

The following event types were observed in the local Sysmon event log:

| Event ID | Description | Local Verification |
|---|---|---|
| 1 | Process Creation | Verified |
| 4 | Sysmon Service State Change | Observed |
| 5 | Process Termination | Observed |
| 16 | Sysmon Configuration Change | Observed |

Activities performed:

- Installed Sysmon on Windows Server.
- Verified that the Sysmon service was running.
- Inspected the Sysmon Operational event log.
- Examined process creation events.
- Identified process names, parent processes and user context.

**Important limitation:** Sysmon was configured as a Splunk Universal Forwarder input, but successful Sysmon event ingestion into Splunk was not confirmed during this investigation.

**Status:** Local Sysmon installation and event verification completed. Splunk ingestion verification remains pending.

Documentation: [Sysmon Setup](sysmon-setup.md)

### D. Splunk Integration and Live Log Collection

Splunk Enterprise was configured to receive Windows event data from the Windows Server environment through Splunk Universal Forwarder.

Activities performed:

- Enabled Splunk receiving on TCP port `9997`.
- Configured Windows Firewall to permit forwarding from the lab server.
- Configured Splunk Universal Forwarder.
- Configured Windows Security, PowerShell Operational and Sysmon Operational inputs.
- Created a dedicated Splunk index named `windows_lab`.
- Redirected the Windows Server event inputs to the dedicated index.
- Verified Windows Security and PowerShell Operational event ingestion.

A Splunk ingestion check returned:

| Log Source | Events Observed |
|---|---:|
| Windows Security | 321 |
| PowerShell Operational | 38 |
| **Total** | **359** |

These counts represent the ingestion results observed during the verification query, not a permanent dataset total.

Sysmon ingestion was not confirmed.

Documentation: [Splunk Integration](splunk-integration.md)

### E. Controlled RDP Authentication Investigation

A controlled RDP authentication scenario was performed using a dedicated, non-administrator lab account named `lab_rdp`.

The main Windows machine was used as the RDP client, and Windows Server was the target.

Activities performed:

1. Created the dedicated lab account.
2. Generated two failed authentication attempts using an incorrect password.
3. Generated a successful RDP login.
4. Executed basic commands inside the RDP session.
5. Investigated the resulting authentication and process creation events in Splunk.

Authentication evidence included:

| Event ID | Observation |
|---|---|
| 4625 | Two failed authentication attempts associated with `lab_rdp` |
| 4624 | Successful logon events associated with `lab_rdp` |
| Logon Type 10 | Confirmed successful RDP authentication |

The two controlled failed authentication events contained:

- Source IP: `192.168.56.1`
- Account: `lab_rdp`
- Status: `0xc000006d`
- SubStatus: `0xc000006a`

The failure codes indicate unsuccessful authentication involving an incorrect password.

The successful RDP authentication was recorded separately with Logon Type 10.

**Important:** The confirmed Type 10 successful RDP event occurred before the two controlled failed attempts in the recorded timeline. Therefore, the investigation does not claim that those failed attempts directly led to that successful session.

Documentation: [RDP Incident Investigation](rdp-incident-investigation.md)

### F. Process Creation Analysis

**Log Source:** Windows Security

**Event ID:** 4688

Investigated process creation activity associated with the `lab_rdp` account.

The investigation identified processes including:

| Process | Parent Process | Purpose |
|---|---|---|
| `cmd.exe` | `explorer.exe` | Command Prompt execution |
| `conhost.exe` | `cmd.exe` | Console host activity |
| `whoami.exe` | `cmd.exe` | User identity inspection |
| `hostname.exe` | `cmd.exe` | Hostname inspection |
| `ipconfig.exe` | `cmd.exe` | Network configuration inspection |

The process records helped demonstrate how Windows Security Event ID 4688 can be used to examine process execution and parent-child relationships.

**Status:** Process creation investigation completed for the controlled lab activity.

## 5. Incident Timeline

The following timestamps were observed in Splunk during the investigation.

**Date:** 19 December 2026

| Time | Event ID | Activity |
|---|---:|---|
| 00:51:41 | 4624 | Successful RDP authentication — Logon Type 10 |
| 00:53:01 | 4688 | `cmd.exe` created |
| 00:53:09 | 4688 | `whoami.exe` created |
| 00:53:13 | 4688 | `hostname.exe` created |
| 00:53:17 | 4688 | `ipconfig.exe` created |
| 01:02:36 | 4625 | Failed authentication for `lab_rdp` |
| 01:02:43 | 4625 | Failed authentication for `lab_rdp` |
| 01:02:59 | 4624 | Successful network logon — Logon Type 3 |
| 01:03:10 | 4624 | Successful network logon — Logon Type 3 |
| 01:03:18 | 4624 | Successful logon — Logon Type 7 |

Additional process creation events were observed after these authentication events.

The timeline represents observed activity. Different logon IDs were recorded, and the events were not assumed to belong to one continuous session without supporting evidence.

The complete investigation and correlation details are documented in [RDP Incident Investigation](rdp-incident-investigation.md).

## 6. Event ID Reference

| Log Source | Event IDs | Purpose |
|---|---|---|
| Windows Security | 4624 | Successful Logon |
| Windows Security | 4625 | Failed Logon |
| Windows Security | 4688 | Process Creation |
| Windows Security | 4776 | NTLM Credential Validation |
| PowerShell Operational | 4103 | Module Logging |
| PowerShell Operational | 4104 | Script Block Logging |
| Sysmon Operational | 1 | Process Creation |
| Sysmon Operational | 4 | Sysmon Service State Change |
| Sysmon Operational | 5 | Process Termination |
| Sysmon Operational | 16 | Sysmon Configuration Change |

Documentation: [Event ID Reference](event-id-reference.md)

## 7. Repository Structure

```text
Windows-Security-Log-Analysis/
│
├── README.md
├── environment-setup.md
├── windows-security-logging.md
├── powershell-logging.md
├── sysmon-setup.md
├── event-id-reference.md
├── splunk-integration.md
├── rdp-incident-investigation.md
│
└── screenshots/
    ├── windows-security-logs/
    ├── powershell-logging/
    ├── sysmon-setup/
    ├── splunk-analysis/
    └── controlled-lab/
```

## 8. Security and GRC Relevance

The activities in this project demonstrate practical concepts relevant to security monitoring, access governance and incident investigation.

| Technical Activity | Security / GRC Relevance |
|---|---|
| Failed authentication monitoring | Authentication controls and account protection |
| Successful RDP authentication | Remote access monitoring |
| Process creation monitoring | Endpoint activity monitoring |
| PowerShell logging | Security logging and monitoring |
| Sysmon configuration | Endpoint visibility and monitoring coverage |
| Splunk log collection | Centralised security monitoring |
| Event correlation | Incident investigation and evidence analysis |
| Investigation documentation | Audit evidence and security reporting |

Potential improvements include reviewing remote access permissions, applying appropriate account lockout policies, maintaining sufficient logging coverage, and periodically reviewing privileged access.

These are recommendations arising from the lab scope, not claims of a completed production control assessment.

## 9. Project Limitations

This is a controlled learning and investigation lab, not a production SOC deployment.

Important limitations:

- The RDP activity was generated intentionally in a controlled environment.
- The failed authentication simulation consisted of two incorrect-password attempts, not a high-volume brute-force attack.
- The successful RDP event and subsequent failed authentication attempts occurred in a different chronological order.
- Windows Security and PowerShell Operational events were confirmed in Splunk.
- Sysmon was verified locally, but its ingestion into Splunk was not confirmed.
- Some additional authentication events had different logon types and Logon IDs; they were not assumed to belong to the same session.
- The investigation did not establish that malicious software or an actual external attacker compromised the server.

Findings are based on the event records observed during the lab exercises.

## 10. Future Improvements

Planned improvements include:

1. Verify Sysmon event ingestion into Splunk.
2. Investigate additional PowerShell script-block activity.
3. Expand process and authentication correlation.
4. Develop reusable SPL searches and detection logic.
5. Explore detection thresholds for repeated failed authentication attempts.
6. Document investigation findings and recommended control improvements.
7. Expand endpoint monitoring coverage where appropriate.

## 11. Learning Outcomes

Through this project, I developed practical experience with:

- Windows Security auditing.
- Authentication event investigation.
- PowerShell logging and event verification.
- Sysmon installation and endpoint telemetry.
- Splunk Universal Forwarder configuration.
- Splunk index and log-source management.
- SPL-based event investigation.
- Windows process creation analysis.
- Event correlation and incident timeline development.
- Evidence-based security investigation and documentation.

---

**Project Status: In Progress**

The controlled Windows authentication and process investigation has been completed. Further development will focus on improving endpoint telemetry coverage, detection logic, investigation reporting and documentation.
