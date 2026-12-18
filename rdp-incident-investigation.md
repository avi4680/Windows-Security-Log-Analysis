# Controlled RDP Authentication and Process Investigation

## 1. Investigation Overview

This investigation examines Windows authentication activity and subsequent process execution in a controlled Windows Server environment.

A dedicated local test account was used to generate failed and successful authentication activity through Remote Desktop Protocol (RDP).

Windows Security auditing was configured to record authentication and process creation events. The collected logs were forwarded to Splunk Enterprise using Splunk Universal Forwarder and investigated using SPL queries.

The objective was to understand how authentication events and process creation records can be examined and correlated during a security investigation.

**Investigation Type:** Controlled Security Lab Exercise

**Target System:** Windows Server 2022

**SIEM:** Splunk Enterprise

**Splunk Index:** `windows_lab`

**Test Account:** `lab_rdp`

---

## 2. Investigation Objectives

The investigation aimed to:

- Generate controlled failed authentication attempts.
- Generate a successful RDP login.
- Examine Windows Security Event IDs 4624 and 4625.
- Identify authentication failure reasons.
- Examine successful logon types.
- Investigate process creation using Event ID 4688.
- Identify processes executed under the test account.
- Examine parent-child process relationships.
- Build a chronological event timeline.
- Identify investigation limitations and potential security monitoring improvements.

---

## 3. Lab Environment

The investigation was performed using a Windows Server virtual machine and Splunk Enterprise installed on the main Windows machine.

| Component | Configuration |
|---|---|
| Target Operating System | Windows Server 2022 |
| Target Hostname | `WIN-KL57B3902AN` |
| Target IP Address | `192.168.56.101` |
| Main Windows Machine | RDP client and Splunk Enterprise |
| Main Machine IP | `192.168.56.1` |
| Network Configuration | VirtualBox Host-only |
| RDP Port | 3389 |
| Splunk Receiving Port | 9997 |
| Splunk Universal Forwarder | Installed on Windows Server |
| Splunk Index | `windows_lab` |
| Test Account | `lab_rdp` |

The dedicated `lab_rdp` account was created as a normal, non-administrator account and added to the Remote Desktop Users group.

The main Windows machine was used to establish the RDP connection to the target server.

---

## 4. Logging and Monitoring Configuration

Before generating authentication activity, the relevant Windows auditing policies were enabled.

### 4.1 Windows Security Auditing

The following audit categories were configured:

| Audit Subcategory | Configuration |
|---|---|
| Logon | Success and Failure |
| Credential Validation | Success and Failure |
| Process Creation | Success |

Command-line process auditing was also enabled through the Windows Registry.

Registry configuration:

```powershell
reg add "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System\Audit" /v ProcessCreationIncludeCmdLine_Enabled /t REG_DWORD /d 1 /f
```

This setting enables the inclusion of command-line information in applicable Event ID 4688 records.

### 4.2 Sysmon

Sysmon was already installed on the Windows Server environment.

The following event types were observed in its local Operational log:

| Event ID | Description |
|---|---|
| 1 | Process Creation |
| 4 | Sysmon Service State Change |
| 5 | Process Termination |
| 16 | Sysmon Configuration Change |

Sysmon installation and local event generation were verified.

**Limitation:** Although the Sysmon Operational channel was configured as a Splunk Forwarder input, successful ingestion of Sysmon events into Splunk was not confirmed during this investigation.

### 4.3 Splunk Integration

Splunk Universal Forwarder was configured to collect the following Windows event channels:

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

Splunk Enterprise was configured to receive forwarded data over TCP port `9997`.

The dedicated `windows_lab` index was created to keep the new lab-generated data separate from the previously imported public sample dataset.

Windows Security and PowerShell Operational ingestion were successfully verified.

---

## 5. Controlled Authentication Test

### 5.1 Test Scenario

A controlled authentication test was performed using the `lab_rdp` account.

The following activities were performed:

1. Opened Remote Desktop Connection on the main Windows machine.
2. Connected to the Windows Server using `192.168.56.101`.
3. Entered an incorrect password twice using the explicitly specified `lab_rdp` username.
4. Reconnected using the correct lab account credentials.
5. Opened Command Prompt inside the remote session.
6. Executed basic system inspection commands.

The test was designed to generate authentication and endpoint activity for investigation.

It was not a high-volume brute-force attack.

### 5.2 Important Data-Quality Note

During an earlier test, the username field was left blank when generating failed login attempts.

Those attempts produced failed authentication records associated with the main Windows user's account rather than `lab_rdp`.

They were treated as unrelated to the controlled test and excluded from the final controlled-failure findings.

The two attempts with the explicitly specified `lab_rdp` username were used for the investigation.

---

## 6. Authentication Event Investigation

### 6.1 Event IDs Examined

| Event ID | Description | Investigation Purpose |
|---|---|---|
| 4624 | Successful Logon | Examine successful authentication |
| 4625 | Failed Logon | Examine unsuccessful authentication |

### 6.2 Failed Authentication — Event ID 4625

Two controlled failed authentication events associated with `lab_rdp` were identified in Splunk.

Observed information:

| Field | Observed Value |
|---|---|
| Event ID | 4625 |
| Account | `lab_rdp` |
| Source IP | `192.168.56.1` |
| Logon Type | 3 |
| Authentication Package | NTLM |
| Status | `0xc000006d` |
| SubStatus | `0xc000006a` |
| Number of Controlled Failed Attempts | 2 |

The observed status codes indicate unsuccessful authentication involving incorrect credentials, with the substatus identifying an incorrect password.

The corresponding Event ID 4625 records were generated during the controlled test.

**Interpretation:**

The two events demonstrate how Windows Security logging records failed authentication activity and provides useful context, including the account, source address, logon type, and failure information.

The recorded Logon Type was 3 (Network). It should not be described as Logon Type 10.

Although the attempts were initiated through the RDP client workflow, the event records themselves showed Logon Type 3.

### 6.3 Splunk Query — Failed Authentication

```spl
index=windows_lab earliest=-60m
| rex "<EventID>(?<EventCode>\d+)</EventID>"
| search EventCode=4625
| rex "<Data Name='TargetUserName'>(?<Username>[^<]+)</Data>"
| rex "<Data Name='IpAddress'>(?<SourceIP>[^<]+)</Data>"
| rex "<Data Name='LogonType'>(?<LogonType>[^<]+)</Data>"
| rex "<Data Name='Status'>(?<Status>[^<]+)</Data>"
| rex "<Data Name='SubStatus'>(?<SubStatus>[^<]+)</Data>"
| rex "<Data Name='AuthenticationPackageName'>(?<AuthPackage>[^<]+)</Data>"
| table _time Username SourceIP LogonType Status SubStatus AuthPackage
| sort 0 _time
```

The query extracts the important authentication fields from the raw XML event records.

### 6.4 Successful Authentication — Event ID 4624

Successful logon events associated with `lab_rdp` were identified in Splunk.

The investigation identified a successful authentication record with:

| Field | Observed Value |
|---|---|
| Event ID | 4624 |
| Account | `lab_rdp` |
| Source IP | `192.168.56.1` |
| Logon Type | 10 |
| Logon Type Description | RemoteInteractive |
| Target Host | `WIN-KL57B3902AN` |

Logon Type 10 represents a successful Remote Desktop or Terminal Services logon.

**Interpretation:**

The Event ID 4624 record with Logon Type 10 confirms successful Remote Desktop authentication for the test account.

Other successful events were also observed with Logon Types 3 and 7.

These event types have different meanings:

| Logon Type | Description |
|---|---|
| 3 | Network |
| 7 | Unlock |
| 10 | RemoteInteractive |

A Type 3 event should not automatically be classified as an interactive RDP session, and a Type 7 event represents an unlock operation.

### 6.5 Splunk Query — Successful RDP Authentication

```spl
index=windows_lab earliest=-30m
| rex "<EventID>(?<EventCode>\d+)</EventID>"
| search EventCode=4624
| rex "<Data Name='TargetUserName'>(?<Username>[^<]+)</Data>"
| rex "<Data Name='TargetDomainName'>(?<Domain>[^<]+)</Data>"
| rex "<Data Name='LogonType'>(?<LogonType>[^<]+)</Data>"
| rex "<Data Name='IpAddress'>(?<SourceIP>[^<]+)</Data>"
| rex "<Data Name='WorkstationName'>(?<Workstation>[^<]+)</Data>"
| search Username="lab_rdp"
| table _time Username Domain LogonType SourceIP Workstation
| sort 0 _time
```

This query filters successful logon records for the test account and displays the associated authentication context.

---

## 7. Process Creation Investigation

### 7.1 Event ID 4688 — A New Process Has Been Created

Windows Security Event ID 4688 records process creation activity.

It can provide details about:

- Process name and executable path.
- Process identifier.
- Parent process.
- Subject account.
- Command-line information, when available and configured.

The investigation focused on process activity associated with the `lab_rdp` account.

### 7.2 Observed Process Activity

The following processes were identified:

| Process | Parent Process | Observed Activity |
|---|---|---|
| `cmd.exe` | `explorer.exe` | Command Prompt launched |
| `conhost.exe` | `cmd.exe` | Console host process |
| `whoami.exe` | `cmd.exe` | User identity inspection |
| `hostname.exe` | `cmd.exe` | Hostname inspection |
| `ipconfig.exe` | `cmd.exe` | Network configuration inspection |

Additional process creation events included ordinary Windows user-session activity such as:

- `explorer.exe`
- `unregmp2.exe`
- `ie4uinit.exe`
- `msedge.exe`
- `rundll32.exe`

These processes were not automatically classified as malicious.

### 7.3 Splunk Query — Process Creation

```spl
index=windows_lab earliest=-60m
| rex "<EventID>(?<EventCode>\d+)</EventID>"
| search EventCode=4688
| rex "<Data Name='SubjectUserName'>(?<Username>[^<]+)</Data>"
| rex "<Data Name='NewProcessName'>(?<ProcessName>[^<]+)</Data>"
| rex "<Data Name='ProcessId'>(?<ProcessID>[^<]+)</Data>"
| rex "<Data Name='CommandLine'>(?<CommandLine>[^<]*)</Data>"
| rex "<Data Name='ParentProcessName'>(?<ParentProcess>[^<]+)</Data>"
| table _time Username ProcessName ProcessID ParentProcess CommandLine
| sort 0 _time
```

### 7.4 Splunk Query — Processes Associated with the Lab Account

```spl
index=windows_lab earliest=-60m
| rex "<EventID>(?<EventCode>\d+)</EventID>"
| search EventCode=4688
| rex "<Data Name='SubjectUserName'>(?<Username>[^<]+)</Data>"
| rex "<Data Name='NewProcessName'>(?<ProcessName>[^<]+)</Data>"
| rex "<Data Name='CommandLine'>(?<CommandLine>[^<]*)</Data>"
| rex "<Data Name='ParentProcessName'>(?<ParentProcess>[^<]+)</Data>"
| search Username="lab_rdp"
| table _time Username ProcessName ParentProcess CommandLine
| sort 0 _time
```

Filtering by the account helped distinguish the test user's process activity from background activity generated by services such as Splunk Universal Forwarder.

### 7.5 Process Investigation Findings

The investigation showed that Windows Security Event ID 4688 can help reconstruct process execution activity.

The parent-child process relationships provided useful context.

For example:

```text
explorer.exe
    |
    └── cmd.exe
          |
          ├── conhost.exe
          ├── whoami.exe
          ├── hostname.exe
          └── ipconfig.exe
```

This illustrates how process creation events can help analysts understand what commands and applications were launched during a user session.

The commands observed in this controlled exercise were legitimate system inspection commands.

No malicious execution was established through these observations.

---

## 8. Incident Timeline

The following timeline was reconstructed from the Splunk results.

**Date:** 19 December 2026

**Time Basis:** Timestamps as displayed in the Splunk search results.

| Time | Event ID | Account | Activity |
|---|---:|---|---|
| 00:51:18 | 4624 | lab_rdp | Successful network logon — Type 3 |
| 00:51:31 | 4624 | lab_rdp | Successful network logon — Type 3 |
| 00:51:41 | 4624 | lab_rdp | Successful RDP authentication — Type 10 |
| 00:51:56 | 4688 | lab_rdp | `explorer.exe` created |
| 00:52:04 | 4688 | lab_rdp | `unregmp2.exe` created |
| 00:52:05 | 4688 | lab_rdp | `ie4uinit.exe` created |
| 00:52:10 | 4688 | lab_rdp | Microsoft Edge processes created |
| 00:53:01 | 4688 | lab_rdp | `cmd.exe` created |
| 00:53:09 | 4688 | lab_rdp | `whoami.exe` created |
| 00:53:13 | 4688 | lab_rdp | `hostname.exe` created |
| 00:53:17 | 4688 | lab_rdp | `ipconfig.exe` created |
| 01:02:36 | 4625 | lab_rdp | Controlled failed authentication |
| 01:02:43 | 4625 | lab_rdp | Controlled failed authentication |
| 01:02:59 | 4624 | lab_rdp | Successful network logon — Type 3 |
| 01:03:10 | 4624 | lab_rdp | Successful network logon — Type 3 |
| 01:03:18 | 4624 | lab_rdp | Successful logon — Type 7 |
| 01:04:54 | 4688 | lab_rdp | `whoami.exe` created |
| 01:05:11 | 4688 | lab_rdp | `hostname.exe` created |

**Important timeline interpretation:**

The successful Type 10 RDP authentication at 00:51:41 occurred before the two controlled failed authentication attempts at 01:02:36 and 01:02:43.

The later successful Type 3 and Type 7 events were observed after the failed attempts.

The investigation therefore does not claim that the two failed attempts were followed by a confirmed new Type 10 RDP login.

The later process events were associated with `lab_rdp`, but their exact session relationship was not conclusively established.

---

## 9. Session Correlation

Event ID 4624 provides a Logon ID that can help correlate authentication events with other Windows events.

The successful logon investigation identified multiple Logon IDs for `lab_rdp`.

The observed values were different across the successful logon records.

This matters because multiple logon events for the same account do not necessarily represent one continuous session.

Although the investigation identified process creation under the `lab_rdp` account, the available analysis did not complete a definitive match between each 4688 process event's subject Logon ID and the successful Type 10 authentication Logon ID.

Therefore:

- Account-level process attribution was observed.
- Chronological relationships were examined.
- Multiple authentication Logon IDs were identified.
- Exact process-to-RDP-session correlation remains a limitation.

This distinction prevents overstatement of the investigation findings.

---

## 10. Key Investigation Findings

| No. | Finding | Evidence | Interpretation |
|---:|---|---|---|
| 1 | Failed authentication attempts were recorded | Two Event ID 4625 records | Incorrect-password attempts against `lab_rdp` |
| 2 | Successful RDP authentication was recorded | Event ID 4624, Logon Type 10 | RemoteInteractive login confirmed |
| 3 | Source address was identifiable | `192.168.56.1` | Main Windows machine was the RDP client |
| 4 | Process creation was recorded | Event ID 4688 | Endpoint execution activity could be examined |
| 5 | User account context was identifiable | `lab_rdp` | Lab user's process activity could be filtered |
| 6 | Parent-child relationships were available | Event ID 4688 | Process execution relationships could be examined |
| 7 | Different logon types and IDs were present | Event ID 4624 | Separate authentication and session events required careful interpretation |

### Overall Assessment

The investigation successfully demonstrated how Windows Security logs and Splunk can be used to examine authentication activity and process execution.

The results also demonstrate the importance of validating account names, source addresses, logon types, timestamps and session identifiers before drawing conclusions.

No actual external compromise or malicious process execution was established by this controlled exercise.

---

## 11. Security Monitoring and Detection Opportunities

The observations suggest several opportunities for improving Windows security monitoring.

### 11.1 Repeated Failed Authentication Monitoring

Repeated Event ID 4625 records for the same account or source address can be monitored for unusual authentication patterns.

Potential monitoring fields:

- Account name.
- Source IP address.
- Logon type.
- Failure status and substatus.
- Number of failures within a defined time window.

### 11.2 Successful Remote Access Monitoring

Successful Event ID 4624 records with Logon Type 10 can be monitored to identify Remote Desktop access.

Potential monitoring fields:

- Account name.
- Source address.
- Target host.
- Logon time.
- Logon ID.

### 11.3 Process Execution Monitoring

Event ID 4688 can support investigations of unexpected process execution.

Potential monitoring fields:

- New process name.
- Parent process.
- User account.
- Command line, when available.
- Process identifier.
- Timestamp.

### 11.4 Event Correlation

Authentication and process activity can be correlated using available account, timestamp and Logon ID information.

Additional correlation identifiers should be used where available.

A single matching username or nearby timestamp should not automatically be treated as proof that two events belong to the same session.

---

## 12. Recommendations

Based on the lab investigation, the following improvements are relevant:

1. Monitor repeated failed logon attempts and investigate unusual patterns.
2. Review Remote Desktop access permissions and restrict access to authorised accounts.
3. Apply suitable account lockout and authentication protection policies.
4. Monitor successful remote logons, especially for sensitive accounts.
5. Maintain Windows Security process creation auditing.
6. Protect command-line logs because they may contain sensitive information.
7. Verify that endpoint telemetry is successfully forwarded to the central SIEM.
8. Periodically review logging coverage and retention.
9. Correlate authentication and process events using appropriate identifiers.
10. Document findings, evidence and investigation limitations.

These are recommendations based on the controlled exercise, not evidence of a completed production security assessment.

---

## 13. Investigation Limitations

The following limitations should be considered when interpreting the results:

- The activity was intentionally generated in a controlled lab.
- The failed authentication simulation involved two incorrect-password attempts, not a high-volume brute-force campaign.
- An earlier test with a blank username generated unrelated failures associated with the main Windows account; those records were excluded from the controlled findings.
- The successful Type 10 RDP authentication occurred before the two controlled failed authentication events.
- Later successful Type 3 and Type 7 events were not treated as confirmed new RDP sessions.
- Exact process-to-session correlation using Logon IDs was not conclusively completed.
- Sysmon was verified locally, but successful Sysmon ingestion into Splunk was not confirmed.
- The investigation did not demonstrate malware execution, credential theft, privilege escalation or an actual external compromise.
- Detection rules were explored as potential improvements; production alerting was not deployed.

These limitations are documented to maintain an evidence-based investigation report.

---

## 14. Conclusion

This controlled investigation demonstrated the use of Windows Security auditing and Splunk Enterprise to examine authentication activity and process creation on a Windows Server system.

Two controlled failed authentication attempts associated with the `lab_rdp` account were identified through Event ID 4625.

A successful RemoteInteractive authentication event was identified through Event ID 4624 with Logon Type 10.

Process creation activity was examined through Event ID 4688, including Command Prompt execution and basic system inspection commands such as `whoami`, `hostname` and `ipconfig`.

The collected events were used to build a chronological investigation timeline and examine authentication and endpoint activity.

The exercise reinforced the importance of event context, timestamp analysis, account attribution, logon types, session identifiers and evidence validation.

Further work can improve Sysmon ingestion, session-level correlation, detection logic and investigation reporting.

---

## 15. References

- [Microsoft Learn — Event ID 4624: An account was successfully logged on](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4624)
- [Microsoft Learn — Event ID 4625: An account failed to log on](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4625)
- [Microsoft Learn — Event ID 4688: A new process has been created](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4688)
- [Microsoft Sysinternals — Sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon)
- [Splunk Documentation — Universal Forwarder](https://docs.splunk.com/Documentation/Forwarder)
