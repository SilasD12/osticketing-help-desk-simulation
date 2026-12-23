# Ticket 01: Account Lockout & Password Reset (`#963597`)

## Ticket Metadata

| Field | Value |
| --- | --- |
| **Ticket ID** | `#963597` |
| **Status** | Resolved |
| **Requester** | George Brown (`george.brown@company.local`, Branch 2 / Finance) |
| **Workstation** | `LAB-PC.company.local` (`192.168.100.6`) |
| **Source** | Phone |
| **Help Topic** | Account Lockout / Password Reset |
| **Assigned Agent** | Tom Brady (Level 1 Support) |
| **Priority / SLA** | Normal / Default SLA (`SEV-C`) |

## User Report

> "Hi IT Support,
> I'm locked out of my account and can't sign in to my workstation (`LAB-PC`). I tried my password a few times this morning and now I'm getting the message that the account is locked. I think I may have been typing my old password after the recent password change, but I'm not sure.
> Could you please unlock my account and reset my password? I'm in Branch 2 Finance and need to get back in as soon as possible to process invoices."

![Ticket #963597 open in osTicket assigned to Tom Brady](screenshots/ticket-963597-01-intake-open.png)

## Triage

- Ticket auto-assigned to **Tom Brady** (Level 1) at **Normal** priority under the `Account Lockout / Password Reset` Help Topic.
- Confirmed single-user impact on `LAB-PC` and verified requester details (`George Brown`, Branch 2 Finance) over the phone before touching the account.

## Resolution (Delegated ADUC on `company.local`)

1. **Unlocked and reset the account via RSAT ADUC (no Domain Admin privileges):**
   - Navigated to `company.local -> CompanySites -> Branch 2 -> Users -> George Brown`.
   - Set a temporary password with **User must change password at next logon** and **Unlock the user's account** both checked.

   ![ADUC Reset Password dialog for George Brown with forced password change and unlock checked](screenshots/ticket-963597-02-aduc-reset-and-unlock.png)

   *(For scripted/bulk checks on `AD-1`, the lab also includes [`Reset-CompUserAccess.ps1`](https://github.com/SilasD12/Active-Directory-Lab-Environment/blob/main/scripts/Reset-CompUserAccess.ps1).)*

2. **Verified least-privilege delegation:**
   - Confirmed the Level 1 technician account (`Tom Brady`) only holds delegated password-reset/unlock permissions on `Branch 2/Users` and is blocked from deleting user objects (`Mary Jane` delete test denied).

   ![Least-privilege check showing Level 1 technician denied from deleting Mary Jane in ADUC](screenshots/ticket-963597-03-verify-least-privilege-delete-denied.png)

3. **Verified forced password change on `LAB-PC`:**
   - Signed in as `COMPANY\george.brown` with the temporary password and confirmed Windows 11 prompted for a new password immediately at logon.

   ![Windows 11 logon screen prompting george.brown to set a new password](screenshots/ticket-963597-04-verify-forced-pwd-change-logon.png)

## Closure

- Sent the resolution reply in osTicket with the temporary password omitted from the ticket thread (shared out-of-band over the phone) and set the ticket status to **Resolved**.

![osTicket #963597 resolution reply from Tom Brady with status set to Resolved](screenshots/ticket-963597-05-ticket-resolved-reply.png)
