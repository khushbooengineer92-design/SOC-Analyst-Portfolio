# Project 01: Windows Event Log Analysis

## Objective
Analyze Windows Security Event Logs to identify suspicious login activity and potential brute-force attacks.

## Scenario
A Windows workstation generated multiple failed login attempts against an administrator account.

## Sample Investigation Data

| Field | Value |
|---|---|
| Event ID | 4625 |
| Account | Admin |
| Failed Attempts | 15 |
| Source IP | 192.168.1.50 |
| Investigation Status | Under Investigation |

*Note: This is simulated training data, not a real security incident.*

## Investigation Goals

1. Identify repeated failed login attempts.
2. Examine the source IP address.
3. Determine whether the activity is suspicious.
4. Recommend appropriate security actions.

## Findings

Based on the simulated Windows Security Event 4625 data:

Multiple failed login attempts were recorded against the Administrator account.

A total of 15 failed login attempts were observed.

The source IP address was 192.168.1.50.

Logon Type 10 indicates Remote Desktop (RDP) login activity.

Status 0xC000006D indicates a logon failure.

Repeated failed RDP authentication attempts may indicate a potential brute-force attack.

Security Assessment

The activity is considered suspicious and requires further investigation.

However, the available evidence is insufficient to confirm a successful brute-force attack or unauthorized access.

## Conclusion

The investigation identified 15 failed RDP login attempts targeting the Administrator account.

Recommended Actions

Review additional Windows Security logs for related login activity.

Check whether any successful login (Event ID 4624) occurred after the failed attempts.

Investigate the source IP address and determine whether it is authorized.

Review account activity for unusual behaviour.

Apply account lockout policies and MFA where appropriate.

Escalate the incident if suspicious activity continues.

Final Investigation Status

Potential Brute-Force Activity – Further Investigation Required
