# Ticket 03: New Hire Onboarding (`Daniel Ortiz`)

## Ticket Metadata

| Field | Value |
| --- | --- |
| **Requester** | Joe Burrow (`joe.burrow@company.local`, Accounting Manager, Branch 2) |
| **Target Systems** | `AD-1.company.local`, `FS-01.company.local`, `LAB-PC.company.local` |
| **Help Topic** | New Hire Onboarding |
| **Department** | Help Desk (Level 1) |
| **Assigned Agent** | Tom Brady (`tom.brady`) |
| **Priority / SLA** | Normal / SEV-C (8-hour business hours) |

## User Report

> "We have a new Payroll Specialist, Daniel Ortiz, joining Branch 2 (Finance). Please set up his domain account, grant access to the Finance shared folder, and ensure standard Finance workstation restrictions apply."

## Triage

- Auto-routed to **Help Desk (Level 1)** under **Normal / SEV-C** via `New Hire Onboarding`.
- Verified requester (`Joe Burrow`) is the Branch 2 Accounting Manager and confirmed target OU (`OU=Users,OU=Branch 2,OU=CompanySites,DC=company,DC=local`) and role group (`SG_B2_Finance`).

## Provisioning & Verification (`AD-1` & `LAB-PC`)

1. **Dry-run onboarding** using [`New-CompUsers.ps1`](https://github.com/SilasD12/Active-Directory-Lab-Environment/blob/main/scripts/New-CompUsers.ps1) with the lab's sample CSV entry for `Daniel Ortiz`:

   ```powershell
   .\New-CompUsers.ps1 -CsvPath .\sample-data\new-hires.example.csv -WhatIf
   ```

2. **Provision the account on `AD-1`:**

   ```powershell
   .\New-CompUsers.ps1 -CsvPath .\sample-data\new-hires.example.csv
   ```

   Verify OU placement, group membership, and forced password change:

   ```powershell
   Get-ADUser daniel.ortiz -Properties Title, Department, pwdLastSet |
     Select-Object SamAccountName, DistinguishedName, Title, Department, Enabled, pwdLastSet
   Get-ADPrincipalGroupMembership daniel.ortiz | Select-Object Name
   ```

3. **Validate end-user experience on `LAB-PC`:**
   - Sign in as `COMPANY\daniel.ortiz` and confirm Windows prompts to change the initial password.
   - Verify `\\FS-01\Finance` is accessible (inherited via `SG_B2_Finance -> DL-Share-Finance-RW`) and `\\FS-01\IT` is denied.
   - Run `gpresult /r` and try opening Control Panel to confirm the `Hide Control Panel` GPO (linked to `CompanySites`, denying `SG_B1_IT` only) applies to `daniel.ortiz`.

## Closure Notes

- Replied to `Joe Burrow` with the new username (`daniel.ortiz@company.local`), OU/group placement, and share access confirmation (temporary password delivered separately, never posted in the ticket).
- Closed within `SEV-C`.
