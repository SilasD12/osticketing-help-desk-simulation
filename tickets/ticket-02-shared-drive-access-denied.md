# Ticket 02: Shared Drive Access Denied (`\\FS-01\Finance`)

## Ticket Metadata

| Field | Value |
| --- | --- |
| **Requester** | Mary Jane (`mary.jane@company.local`, Branch 2 / Finance) |
| **Workstation / Server** | `LAB-PC.company.local` -> `FS-01.company.local` (`192.168.100.101`) |
| **Help Topic** | Access / Permission Issue |
| **Department** | Help Desk (Level 1) -> Systems Administration (Level 2) |
| **Assigned Agent** | Tom Brady (triage) -> Mike Smith (resolution) |
| **Priority / SLA** | High / SEV-B (4-hour 24/7) |

## User Report

> "I'm getting an `Access is denied` error when I try to open `\\FS-01\Finance` from `LAB-PC`. I need access to the accounts payable spreadsheets."

## Triage

- Auto-routed under **High / SEV-B** via `Access / Permission Issue` because the user is blocked from departmental files.
- Verified `FS-01` is reachable from `LAB-PC` (`Test-NetConnection FS-01.company.local -Port 445`) to rule out a network or SMB service outage before checking permissions.

## Investigation & Fix (`AD-1` & `FS-01`)

1. **Verify share and NTFS permissions on `FS-01`** (this lab uses **AGDLP**: `Account -> SG_B2_Finance -> DL-Share-Finance-RW -> Modify on C:\Shares\Finance`):

   ```powershell
   # On FS-01
   Get-SmbShareAccess -Name Finance
   (Get-Acl C:\Shares\Finance).Access | Format-Table IdentityReference, FileSystemRights, AccessControlType
   ```

   Expected: SMB grants `Authenticated Users: Change`; NTFS inheritance is disabled and grants `COMPANY\DL-Share-Finance-RW: Modify`.

2. **Check AGDLP group nesting and user membership on `AD-1`:**

   ```powershell
   Get-ADGroupMember DL-Share-Finance-RW | Select-Object Name, ObjectClass
   Get-ADPrincipalGroupMembership mary.jane | Select-Object Name
   ```

3. **Remediate missing group membership** (after confirming manager approval from `Joe Burrow` in an internal ticket note):

   ```powershell
   Add-ADGroupMember -Identity SG_B2_Finance -Members mary.jane
   ```

4. **Refresh Kerberos group membership on `LAB-PC`:**
   - Group membership changes do not take effect in an active Windows logon session until the Kerberos token refreshes.
   - Have `mary.jane` sign out and back in on `LAB-PC` (or verify with `whoami /groups` after re-logon).

5. **Verify on `LAB-PC`:**
   - Open `\\FS-01\Finance` and confirm read/write access (create and delete a test file).
   - Confirm least privilege still holds: `\\FS-01\IT` still returns `Access Denied`.

## Closure Notes

- Logged the AGDLP membership audit (`mary.jane -> SG_B2_Finance -> DL-Share-Finance-RW`), manager approval note, and verification results.
- Confirmed user can open and save files in `\\FS-01\Finance` and closed the ticket within `SEV-B`.
