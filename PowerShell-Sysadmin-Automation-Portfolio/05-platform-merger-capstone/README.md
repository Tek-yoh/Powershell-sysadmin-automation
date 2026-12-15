# Capstone — Script the Merger, End to End, GPO Baseline Included

## Scenario
Create a merged Platform department, provision two backfill accounts, enforce the required password baseline, deploy an enforced GPO with drive mapping, logon script, and screen-lock policy, grant group access, and verify both users.

## Work completed
- Created the Platform OU and provisioned Diego Ruiz (druiz) and Sara Lin (slin).
- Set the domain minimum password length to 10 characters. The initial attempt used an incorrect cmdlet name; the corrected Set-ADDefaultDomainPasswordPolicy command succeeded.
- Created Platform-Baseline, linked it to the Platform OU, and configured the Z: drive mapping to \\fileserver\platform.
- Configured platform-login.ps1 and a 10-minute screen-lock timeout.
- Marked the GPO as enforced.
- Added both users to Platform-Team.
- Ran RSoP checks for both users and performed login verification as part of the capstone workflow.
- Completed the capstone mission; the final overview shows all five PowerShell missions complete.

## Representative commands

The following commands summarize the work shown in the lab evidence. Passwords are intentionally redacted.

```powershell
New-ADOrganizationalUnit -Name "Platform"
New-ADUser -Name "Diego Ruiz" -SamAccountName druiz -Path "Platform" -AccountPassword "********"
New-ADUser -Name "Sara Lin" -SamAccountName slin -Path "Platform" -AccountPassword "********"
Set-ADDefaultDomainPasswordPolicy -MinPasswordLength 10
New-GPO -Name "Platform-Baseline"
New-GPLink -Name "Platform-Baseline" -Target "Platform"
Set-GPDriveMapping -Name "Platform-Baseline" -Letter "Z:" -Path "\\fileserver\platform"
Set-GPLoginScript -Name "Platform-Baseline" -Script "platform-login.ps1"
Set-GPScreenLockTimeout -Name "Platform-Baseline" -Minutes 10
Set-GPO -Name "Platform-Baseline" -Enforced Yes
Add-ADGroupMember -Identity Platform-Team -Members druiz
Add-ADGroupMember -Identity Platform-Team -Members slin
Get-GPResultantSetOfPolicy -User druiz
Get-GPResultantSetOfPolicy -User slin
Test-ADUserLogin -Identity druiz
```

## Screenshots

Screenshots are numbered in the order that best explains the workflow. They include mission context, relevant console output or phase completion, and the final result where available.

- `01-capstone-mission-brief.png`
- `02-platform-ou-accounts-and-password-phase-complete.png`
- `03-platform-ou-user-and-password-commands.png`
- `04-platform-gpo-configuration-phase-complete.png`
- `05-gpo-enforcement-group-access-and-rsop.png`
- `06-final-user-verification-objectives.png`
- `07-rsop-and-login-test-console-output.png`
- `08-capstone-ticket-resolved.png`
- `09-powerShell-module-mastery-overview.png`

## Notes
The console screenshot records an initial cmdlet-name error followed by the successful corrected command. Password values are masked. Only the commands and outcomes visible in the supplied evidence are described.
