# Script the Onboarding — Engineering GPO Baseline

## Scenario
Create an Engineering department and user, configure a department baseline GPO, grant group access, verify the effective policy with RSoP, and test account login.

## Work completed
- Created the Engineering OU and Tom Baker (tbaker).
- Set the domain minimum password length to 8 characters for this mission.
- Created Engineering-Baseline and linked it to the Engineering OU.
- Configured drive mapping for Z: to \\fileserver\engineering and the engineering-login.ps1 logon script.
- Added tbaker to Engineering-Team.
- Ran RSoP to confirm the drive mapping and login script were applied, then tested the account login.

## Representative commands

The following commands summarize the work shown in the lab evidence. Passwords are intentionally redacted.

```powershell
New-ADOrganizationalUnit -Name "Engineering"
New-ADUser -Name "Tom Baker" -SamAccountName tbaker -Path "Engineering" -AccountPassword "********"
Set-ADDefaultDomainPasswordPolicy -MinPasswordLength 8
New-GPO -Name "Engineering-Baseline"
New-GPLink -Name "Engineering-Baseline" -Target "Engineering"
Set-GPDriveMapping -Name "Engineering-Baseline" -Letter "Z:" -Path "\\fileserver\engineering"
Set-GPLoginScript -Name "Engineering-Baseline" -Script "engineering-login.ps1"
Add-ADGroupMember -Identity Engineering-Team -Members tbaker
Get-GPResultantSetOfPolicy -User tbaker
Test-ADUserLogin -Identity tbaker
```

## Screenshots

Screenshots are numbered in the order that best explains the workflow. They include mission context, relevant console output or phase completion, and the final result where available.

- `01-mission-brief.png`
- `02-provisioning-and-gpo-phases-complete.png`
- `03-powershell-provisioning-and-gpo-configuration.png`
- `04-rsop-and-login-verification.png`
- `05-ticket-resolved.png`

## Notes
The screenshots document a simulated PowerShell lab. The RSoP output and mission completion screen are included as verification evidence.
