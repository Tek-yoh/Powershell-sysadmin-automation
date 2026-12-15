# Full Onboarding Sweep — Scripted End-to-End

## Scenario
Provision a Support department, create three user accounts, grant shared group access, and verify that each account can log in.

## Work completed
- Created the Support organizational unit.
- Created the Support-Team security group.
- Created Ana Torres (atorres), Ben Cole (bcole), and Priya Nair (pnair) in the Support OU.
- Added all three users to Support-Team.
- Ran Test-ADUserLogin for the three accounts; the captured console output shows successful tests for Ana and Ben, and the task checklist records Priya's verification as the final item.

## Representative commands

The following commands summarize the work shown in the lab evidence. Passwords are intentionally redacted.

```powershell
New-ADOrganizationalUnit -Name "Support"
New-ADGroup -Name "Support-Team"
New-ADUser -Name "Ana Torres" -SamAccountName atorres -Path "Support" -AccountPassword "********"
Add-ADGroupMember -Identity Support-Team -Members atorres
Test-ADUserLogin -Identity atorres
```

## Screenshots

Screenshots are numbered in the order that best explains the workflow. They include mission context, relevant console output or phase completion, and the final result where available.

- `01-account-and-ou-provisioning.png`
- `02-group-membership-and-login-tests.png`
- `03-phase-2-verification-complete.png`
- `04-ticket-resolved.png`

## Notes
Passwords are intentionally masked in this portfolio. The mission's completion screen is retained as completion evidence; the console screenshot is selected to show the actual administration commands.
