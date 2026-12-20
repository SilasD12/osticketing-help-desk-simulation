# Ticket 05: Suspicious Failed Logons Alert (Critical / SEV-A)

## Ticket Metadata

| Field | Value |
| --- | --- |
| **Requester** | IT Monitoring / Silas Daley (`silas.daley@company.local`) |
| **Affected Account** | Mary Jane (`mary.jane@company.local`, Branch 2 / Finance) |
| **Systems Investigated** | `AD-1.company.local` (`192.168.100.5`), `LAB-PC.company.local` (`192.168.100.6`) |
| **Help Topic** | Security Concern |
| **Department** | Systems Administration (Level 2) |
| **Assigned Agent** | Mike Smith (`mike.smith`), IT Lead (`Silas Daley`) notified |
| **Priority / SLA** | Emergency / SEV-A (1-hour 24/7) |

## Alert / Report

> "Security log alert on `AD-1`: repeated failed logon attempts (Event ID `4625`) detected for `COMPANY\mary.jane` from `192.168.100.6` (`LAB-PC`) outside normal activity."

## Triage

- Auto-routed straight to **Systems Administration (Level 2)** at **Emergency / SEV-A** (1-hour resolution target, 15-minute first response).
- Immediately flagged as potential brute-force or unauthorized credential attempt.

## Containment & Investigation (`AD-1`)

1. **Contain immediately — disable the affected account** to block further logon attempts while investigating:

   ```powershell
   Disable-ADAccount -Identity mary.jane
   ```

   *(If this were confirmed as a departing/compromised account requiring full offboarding, [`Disable-CompUser.ps1`](https://github.com/SilasD12/Active-Directory-Lab-Environment/blob/main/scripts/Disable-CompUser.ps1) would strip group memberships, randomize the password, log the ticket ID in `Description`, and move the account to `OU=Disabled Users`.)*

2. **Pull Security Event Logs (`4625` failed / `4624` successful) on `AD-1`:**

   ```powershell
   Get-WinEvent -FilterHashtable @{
     LogName = 'Security'
     Id      = 4624, 4625
     StartTime = (Get-Date).AddHours(-2)
   } | Where-Object { $_.Message -match 'mary\.jane' } |
     Select-Object TimeCreated, Id, @{Name='Summary';Expression={($_.Message -split "`n")[0]}} |
     Format-Table -AutoSize
   ```

   *(Also inspect in Event Viewer -> **Windows Logs -> Security** -> Filter by `4624, 4625`, recording exact timestamps, Logon Type, Workstation Name, Source Network Address, and Failure Reason / Status code.)*

3. **Verify with the user and manager:**
   - Contacted `Mary Jane` and `Joe Burrow` out-of-band to confirm whether the attempts were hers or unauthorized.
   - Logged the full event timeline (first `4625`, count of failures, any intervening `4624`, and time of account disable) as an internal note in osTicket.

4. **Remediate & restore access:**
   - Once cleared for recovery, reset the password with forced change at next logon and re-enable the account:

   ```powershell
   .\Reset-CompUserAccess.ps1 -SamAccountName mary.jane -Unlock -ResetPassword -TicketId INC-0005
   Enable-ADAccount -Identity mary.jane
   ```

   - Confirm `mary.jane` signs into `LAB-PC` cleanly with a new password and generates a legitimate `4624` event on `AD-1`.

## Closure Notes

- Documented the complete incident timeline, Event IDs (`4625`/`4624`), source IP (`192.168.100.6`), containment action, password reset, and user verification.
- Recommended enabling an Account Lockout Policy in Default Domain Policy (noted in the AD lab's GPO roadmap) to throttle repeated failed logon attempts automatically.
- Closed within the 1-hour `SEV-A` SLA.
