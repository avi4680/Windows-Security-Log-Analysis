# Windows Security Logging

## 1. Objective

Understand how Windows records security-related activities and use Event Viewer to inspect authentication events.

## 2. Log Source

**Log:** Windows Security

**Location:** Event Viewer → Windows Logs → Security

Windows Security logs provide information about authentication, account activity, and other security-related operations.

## 3. Events Studied

| Event ID | Description |
|---|---|
| 4624 | Successful logon |
| 4625 | Failed logon |

### Event ID 4624 — Successful Logon

Records a successful logon event.

Useful fields to inspect:

- Account Name
- Logon Type
- Workstation Name
- Source Network Address
- Time Created

### Event ID 4625 — Failed Logon

Records an unsuccessful logon attempt.

Useful fields to inspect:

- Account Name
- Failure Reason
- Status and Sub Status
- Logon Type
- Source Network Address
- Time Created

## 4. Lab Activities

- Opened Windows Event Viewer.
- Navigated to Windows Logs → Security.
- Generated test authentication activity.
- Examined successful and failed logon events.
- Inspected event details and relevant fields.
- Captured screenshots for documentation.

## 5. SOC Relevance

Authentication logs can help analysts:

- Identify repeated failed login attempts.
- Investigate unusual authentication activity.
- Examine successful logons following failed attempts.
- Build timelines of account access activity.

**Important:** A failed login alone does not prove an attack. Analysts should consider the account, source, frequency, logon type, and surrounding events.

## 6. Evidence

Screenshots are stored in:

`screenshots/windows-security-logs/`

## 7. Next Steps

- Investigate repeated authentication failures.
- Compare successful and failed logon activity.
- Develop Splunk searches for authentication events.
- Document investigation findings.
