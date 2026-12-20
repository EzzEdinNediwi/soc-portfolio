
# Windows Event Log Investigation

## Project Overview
Hands-on investigation of Windows Security Events using Windows Event Viewer.

## Environment
- Operating System: Windows
- Tool: Windows Event Viewer
- Log Source: Windows Security Log

## Events Investigated

| Event ID | Description |
|---|---|
| 4624 | Successful Logon |
| 4625 | Failed Logon |
| 4740 | Account Lockout |

## Investigation 1: Successful Logon
- Event ID: 4624
- Logon Type: 5
- Account: SYSTEM

Finding:
A successful service logon was recorded using the SYSTEM account.

## Investigation 2: Failed Logon
- Event ID: 4625
- Logon Type: 2
- Status: 0xC000006D
- SubStatus: 0xC0000380

Finding:
A controlled failed Windows PIN attempt was recorded.

The SubStatus indicated a smart-card wrong PIN authentication status.

## Investigation 3: Account Lockout
- Event ID: 4740
- Result: No events found.

Note:
No account lockout events were present in the inspected Security log.

## Skills Practiced
- Windows Event Viewer navigation
- Security log filtering
- Windows authentication event analysis
- Understanding logon types and status codes
- Basic security investigation and documentation

## Conclusion
This exercise provided practical experience investigating Windows authentication events and understanding how SOC analysts review security logs.

This was a controlled personal lab exercise, not a production environment investigation.
