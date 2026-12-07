# Project 02: Windows Successful Logon Analysis – Event ID 4624

## 1. Objective
Analyze a Windows Security Event ID 4624 to understand successful service logons and identify relevant authentication details.

## 2. Lab Environment
- Operating System: Windows 11
- Tool: Windows Event Viewer
- Log Source: Windows Logs → Security
- Event ID: 4624
- Case Type: Local learning lab
- Data: Sanitized findings

## 3. Investigation Findings

| Field | Observation |
|---|---|
| Event ID | 4624 |
| Event Description | Successful Logon |
| Logon Type | 5 – Service |
| Account | Redacted computer account |
| Logon Process | Advapi |
| Process Name | services.exe |
| Source IP Address | Not available (-) |

## 4. Analysis

- Event ID 4624 indicates a successful logon.
- Logon Type 5 is associated with a Windows service logon.
- Advapi was observed as the logon process.
- The process name was services.exe, a Windows service-control process.
- The source IP address was unavailable.

These observations are consistent with a Windows service logon.

## 5. SOC Assessment

**Initial Assessment:** Consistent with normal Windows service activity – Further Context Checks Recommended.

The available event fields do not independently establish malicious activity or prove that the activity is legitimate.

## 6. Recommended Investigation Steps

1. Review the event timestamp and surrounding Security logs.
2. Verify the account and service identity.
3. Check whether the associated service is expected.
4. Correlate with other authentication and service-related events.
5. Investigate further if unusual activity is identified.

## 7. Skills Demonstrated

- Windows Event Viewer navigation
- Windows Security Event ID analysis
- Successful logon investigation
- Logon Type interpretation
- Authentication process analysis
- Process identification
- Evidence-based SOC assessment
- Security investigation documentation

## 8. Learning Outcome

Learned how to investigate a successful Windows service logon using Event ID 4624 and document findings without making unsupported security conclusions.

**Note:** This is a beginner-level practical learning exercise and does not represent professional SOC employment experience.
