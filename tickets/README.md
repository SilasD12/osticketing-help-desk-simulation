# Ticket Workflows

Tickets are submitted from the domain-joined Windows 11 client using `homelab.local` user accounts, routed by Help Topic and SLA in osTicket, worked against Windows Server 2025 / Windows 11, and documented using [template.md](template.md).

## Support Scenarios

| # | Scenario | Requester (OU) | Help Topic | Priority / SLA | Tier | Troubleshooting Focus |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Account Lockout & Password Reset | Alice Smith (Accounting) | Password Reset | Normal / SEV-C | Level 1 | Verify identity, locate user in ADUC (`Accounting` OU), unlock account / reset password, confirm workstation logon |
| 2 | Software Installation | Jack Smart (Accounting) | Software Installation | Normal / SEV-C | Level 1 | Authenticate with admin credentials on Win11, install requested application (Adobe Reader), verify launch |
| 3 | Network Connectivity | Diana Prince (Accounting) | Network Connectivity Issue | High / SEV-B | Level 2 | Run `ipconfig /all`, verify NIC state, confirm DNS points to DC, test gateway/DC reachability with `ping` and `nslookup` |
| 4 | New Hire Onboarding | Jane Doe (Management) | New Hire Onboarding | Normal / SEV-C | Level 1 | Provision AD account in target OU, enforce password change at first logon, assign security groups, send account details (excluding password) |
| 5 | Shared Printer Offline | Bob Jones (Management) | Equipment Request | Low / SEV-C | Level 1 | Inspect print queue and printer configuration, restart Windows `Print Spooler` service, confirm printer returns online |
| 6 | Remote VPN Access | Alice Smith (Accounting) | Access / Permission Issue | High / SEV-B | Level 2 | Log manager approval as an internal ticket note, add account to `VPN-Users` AD security group, confirm access |
| 7 | Shared Drive Access Denied | Diana Prince (Accounting) | Access / Permission Issue | High / SEV-B | Level 2 | Review share and NTFS permissions on the server, inspect user AD group membership, add to appropriate file-access group, verify access |
| 8 | Recurring BSOD (Escalation) | John Smith (Management) | Equipment Request -> High | High / SEV-B | Level 1 -> Level 2 | Level 1 collects Event Viewer crash logs and frequency, escalates with internal notes; Level 2 reviews logs and documents hardware replacement/warranty steps |
| 9 | Outlook Not Syncing | Mark Strong (Management) | Network Connectivity Issue | Normal / SEV-C | Level 1 | Check network connectivity and DNS resolution, verify client mail settings, rebuild/restart Outlook profile |
| 10 | Suspicious Account Logons | IT Monitoring (Internal) | Security Concern | Emergency / SEV-A | Level 2 | Immediately disable affected AD account, inspect DC Security Event Log for Event IDs `4624` and `4625`, build incident timeline, reset credentials before re-enabling |

## Escalation Flow

1. **Level 1 (Help Desk):** Triages incoming tickets, checks auto-assigned priority/SLA, handles standard requests, and gathers logs/diagnostics before escalating.
2. **Level 2 (Systems Administration):** Takes ownership of high/emergency issues, AD/permissions changes, network diagnostics, hardware escalations, and security alerts.
3. **Management:** Notified for SLA breaches, security incidents, or policy/approval sign-offs.
