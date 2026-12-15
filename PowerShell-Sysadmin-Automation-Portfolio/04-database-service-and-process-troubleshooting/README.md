# Two Departments Filing Tickets — Database Service and Runaway Processes

## Scenario
Restore the MSSQLSERVER service and its automatic startup, stop the two unintended processes, and preserve the legitimate IIS and SQL Server processes.

## Work completed
- Started the MSSQLSERVER service and set its startup type to Automatic.
- Reviewed the process list and identified sync-agent.exe and log-shipper.exe as the unwanted processes.
- Preserved w3wp.exe and sqlservr.exe because both are legitimate processes that must remain running.
- Stopped the unwanted processes and reviewed the process list again.
- Completed the mission's service and process recovery checks.

## Representative commands

The following commands summarize the work shown in the lab evidence. Passwords are intentionally redacted.

```powershell
Get-Service
Start-Service -Name MSSQLSERVER
Set-Service -Name MSSQLSERVER -StartupType Automatic
Get-Process
Stop-Process -Name sync-agent.exe
Stop-Process -Name log-shipper.exe
Get-Process
```

## Screenshots

Screenshots are numbered in the order that best explains the workflow. They include mission context, relevant console output or phase completion, and the final result where available.

- `01-mission-brief.png`
- `02-process-remediation-objectives.png`
- `03-database-service-and-first-process-review.png`
- `04-second-process-review.png`
- `05-final-process-verification.png`
- `06-ticket-resolved.png`

## Notes
The sequence of console captures is retained to show the investigation and remediation progression. The lab's completion screen is included as the final outcome.
