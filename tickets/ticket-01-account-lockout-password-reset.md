# Ticket 01: Account Lockout & Password Reset

## Ticket Metadata

| Field | Value |
| --- | --- |
| **Requester** | George Brown (`george.brown@company.local`, Branch 2 / Finance) |
| **Workstation** | `LAB-PC.company.local` (`192.168.100.6`) |
| **Help Topic** | Password Reset |
| **Department** | Help Desk (Level 1) |
| **Assigned Agent** | Tom Brady (`tom.brady`) |
| **Priority / SLA** | Normal / SEV-C (8-hour business hours) |

## User Report

> "I got locked out of my workstation (`LAB-PC`) this morning after mistyping my password a few times and can't sign back in to finish my Finance reports."

## Triage

- Auto-routed to **Help Desk (Level 1)** under **Normal / SEV-C** via the `Password Reset` Help Topic.
- Confirmed single-user impact (other Branch 2 users can still authenticate to `AD-1`).
- Verified requester identity before making account changes.

## Investigation & Fix (`AD-1`)

1. **Check account status (read-only first)** using the lab's [`Reset-CompUserAccess.ps1`](https://github.com/SilasD12/Active-Directory-Lab-Environment/blob/main/scripts/Reset-CompUserAccess.ps1) script or `Get-ADUser` on `AD-1`:

   ```powershell
   .\Reset-CompUserAccess.ps1 -SamAccountName george.brown
   ```

   Or directly with the AD module:

   ```powershell
   Get-ADUser george.brown -Properties LockedOut, PasswordExpired, AccountLockoutTime, BadPwdCount, Enabled |
     Select-Object SamAccountName, Enabled, LockedOut, BadPwdCount, AccountLockoutTime, PasswordExpired
   ```

2. **Unlock account and set a temporary password** requiring a change at next logon:

   ```powershell
   .\Reset-CompUserAccess.ps1 -SamAccountName george.brown -Unlock -ResetPassword -TicketId INC-0001
   ```

   (Equivalent in ADUC: `CompanySites -> Branch 2 -> Users -> George Brown` -> **Account** tab -> check **Unlock account**, then **Reset Password** with **User must change password at next logon** checked.)

3. **Verify on `LAB-PC`:**
   - Have `george.brown` sign in with the temporary password and set a new password.
   - Confirm access to `\\FS-01\Finance` still works normally.

## Closure Notes

- Documented account unlock and forced password change in the ticket thread (never recording the temporary password in the ticket).
- Confirmed `george.brown` signed into `LAB-PC` successfully and closed the ticket within `SEV-C`.
