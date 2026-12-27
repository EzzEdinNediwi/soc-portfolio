# Windows Event Log Investigation

## Project Overview
This project documents a beginner-level personal lab exercise using Windows Event Viewer to inspect Windows Security events related to authentication.

## Environment
- Operating System: Windows
- Tool: Windows Event Viewer
- Log Source: Windows Security log
- Environment: Personal computer / standalone WORKGROUP lab

No real usernames, computer names, IP addresses, or account identifiers are included in this report.

## Events Investigated

| Event ID | Description |
|---|---|
| 4624 | Successful logon |
| 4625 | Failed logon |
| 4740 | Account lockout |

## Investigation 1: Successful Logon

- Event ID: 4624
- Logon Type: 5
- Account shown: SYSTEM

**Finding:** A successful service logon was recorded using the SYSTEM account. Logon Type 5 is associated with a service logon. This can be normal Windows activity; an analyst should consider the event's context rather than treating every successful logon as suspicious.

## Investigation 2: Failed Logon

- Event ID: 4625
- Logon Type: 2
- Status: `0xC000006D`
- SubStatus: `0xC0000380`

**Finding:** A controlled failed Windows sign-in attempt was generated during the exercise. The status represents a general logon failure. The substatus is associated with a smart-card wrong-PIN status; in this test it was observed during the user's controlled PIN attempt.

The event's target username and domain fields were recorded as `-`, so this investigation does not identify a confirmed target account. The Subject section identifies the security context that initiated the event and should not automatically be treated as the failed target account.

## Investigation 3: Account Lockout

- Event ID checked: 4740
- Result: No matching events found in the inspected Security log.

**Finding:** No Event ID 4740 entries were present in the inspected log. This was a standalone WORKGROUP computer rather than an Active Directory domain environment, so the absence of this event is not unexpected.

## Practical Skills Practised
- Opening Event Viewer with `eventvwr.msc`.
- Navigating to Windows Logs → Security.
- Filtering Security events by Event ID.
- Reviewing General and Details/XML event fields.
- Distinguishing the Subject section from the target account fields.
- Using PowerShell commands such as `whoami` and `Get-LocalUser` to inspect local account context.
- Interpreting logon types and authentication status codes at a beginner level.

## Basic SOC Investigation Approach
When reviewing an authentication event:
1. Identify the event ID and timestamp.
2. Review the logon type and account fields.
3. Inspect status and substatus values when present.
4. Check the source and surrounding events where the log provides that information.
5. Compare the activity with expected user or system behavior.
6. Document findings and escalate suspicious activity according to the organization's process.

## Conclusion
This exercise provided practical experience filtering and reviewing Windows Security events and understanding basic authentication telemetry.

This was a controlled personal lab exercise, not a production investigation or professional SOC experience.
