# Server Feels Sluggish — High CPU and a Stopped Service

## Scenario
Restore the IIS service, configure automatic startup, identify abnormal background processes, stop only the unintended processes, and confirm service recovery.

## Work completed
- Started the W3SVC service.
- Changed the W3SVC startup type to Automatic.
- Reviewed running processes and identified update-checker.exe and backup-agent.exe as unwanted processes.
- Preserved w3wp.exe because it is the legitimate IIS worker process.
- Stopped the unwanted processes and completed the mission's server-recovery verification.

## Representative commands

The following commands summarize the work shown in the lab evidence. Passwords are intentionally redacted.

```powershell
Get-Service
Start-Service -Name W3SVC
Set-Service -Name W3SVC -StartupType Automatic
Get-Process
Stop-Process -Name update-checker.exe
Stop-Process -Name backup-agent.exe
```

## Screenshots

Screenshots are numbered in the order that best explains the workflow. They include mission context, relevant console output or phase completion, and the final result where available.

- `01-mission-objectives.png`
- `02-process-remediation-checklist.png`
- `03-service-and-process-commands.png`
- `04-ticket-resolved.png`

## Notes
The screenshots show the simulated lab console and the completed mission. The portfolio describes the environment as a simulation, not a production server.
