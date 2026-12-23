# Ticket Scenarios

End-to-end support tickets built to run against the `company.local` Active Directory lab ([Active-Directory-Lab-Environment](https://github.com/SilasD12/Active-Directory-Lab-Environment)) and the routed osTicket container (`http://10.126.148.11/`).

Each ticket is submitted from `LAB-PC` (`192.168.100.6`) as a `company.local` user, routed in osTicket by Help Topic and SLA, worked on `AD-1` (`192.168.100.5`) / `FS-01` (`192.168.100.101`) / `LAB-PC`, and closed using [template.md](template.md).

## Core Tickets

| # | Ticket | Requester | Priority / SLA | Tier | Key Skills |
| --- | --- | --- | --- | --- | --- |
| 1 | [Account Lockout & Password Reset (`#963597`)](ticket-01-account-lockout-password-reset.md) | George Brown (Finance) | Normal / SEV-C | Level 1 | Delegated RSAT ADUC unlock & forced password reset, least-privilege verification, Win11 logon check |
| 2 | [Shared Drive Access Denied (`\\FS-01\Finance`)](ticket-02-shared-drive-access-denied.md) | Mary Jane (Finance) | High / SEV-B | Level 1 -> Level 2 | SMB vs. NTFS ACLs on `FS-01`, AGDLP group nesting (`SG_B2_Finance` -> `DL-Share-Finance-RW`), Kerberos token refresh |
| 3 | [New Hire Onboarding (`Daniel Ortiz`)](ticket-03-new-hire-onboarding.md) | Joe Burrow (Finance) | Normal / SEV-C | Level 1 | `New-CompUsers.ps1`, OU placement, AGDLP share access, `Hide Control Panel` GPO verification (`gpresult /r`) |
| 4 | [Workstation DNS & Domain Connectivity Failure](ticket-04-dns-connectivity-escalation.md) | George Brown (Finance) | High / SEV-B | Level 1 -> Level 2 | `ipconfig /all`, `nslookup`, AD SRV records, DHCP Option `006` on `AD-1`, L1 -> L2 escalation |
| 5 | [Suspicious Failed Logons Alert](ticket-05-suspicious-logon-alert.md) | IT Monitoring (Internal) | Emergency / SEV-A | Level 2 | 1-hour SLA response, account containment (`Disable-ADAccount`), Security Event Logs (`4624`/`4625`), incident timeline |

## Escalation Flow

1. **Level 1 (Help Desk — `Tom Brady`):** Triages incoming tickets, checks auto-assigned priority/SLA, resolves frontline requests, and gathers diagnostics before escalating.
2. **Level 2 (Systems Administration — `Mike Smith`):** Handles escalated tickets, `FS-01` share/NTFS issues, DNS/DHCP troubleshooting, and `SEV-A` security alerts.
3. **IT Management (`Silas Daley`):** Notified for `SEV-A` security incidents, SLA breaches, and access approvals.
