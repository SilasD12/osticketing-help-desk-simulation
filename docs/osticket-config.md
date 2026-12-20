# osTicket Configuration

Configuration for departments, staff agents, end users, SLA plans, help topics, and escalation tiers inside osTicket, mapped to the `company.local` Active Directory domain.

## Departments

| Department | Manager | Scope |
| --- | --- | --- |
| Help Desk (Level 1) | Silas Daley | Frontline triage, password resets, account unlocks, software installs, onboarding, basic connectivity checks |
| Systems Administration (Level 2) | Silas Daley | Escalated tickets, AD/GPO administration, `FS-01` share/NTFS permissions, DNS/DHCP issues, security log investigations |

## Agents

| Agent | Role | Department | AD Account |
| --- | --- | --- | --- |
| Silas Daley | IT Lead / Manager | All Departments | `silas.daley@company.local` |
| Tom Brady | Help Desk Technician (Level 1) | Help Desk (Level 1) | `tom.brady@company.local` |
| Mike Smith | Systems Administrator (Level 2) | Systems Administration (Level 2) | `mike.smith@company.local` |

## Registered End Users

End users registered in osTicket correspond to Finance users in `CompanySites/Branch 2/Users`:

| User | Role | OU / Group | Email |
| --- | --- | --- | --- |
| George Brown | Financial Analyst | Branch 2 (`SG_B2_Finance`) | `george.brown@company.local` |
| Joe Burrow | Accounting Manager | Branch 2 (`SG_B2_Finance`) | `joe.burrow@company.local` |
| Mary Jane | Accounts Payable Specialist | Branch 2 (`SG_B2_Finance`) | `mary.jane@company.local` |

## SLA Plans

| SLA Plan | Grace Period | Schedule |
| --- | --- | --- |
| SEV-A (Critical) | 1 hour | 24/7 |
| SEV-B (High) | 4 hours | 24/7 |
| SEV-C (Normal) | 8 hours | Business hours |

## Help Topics

Help topics auto-assign incoming tickets to the right department, priority, and SLA plan:

| Help Topic | Default Priority | Department | SLA |
| --- | --- | --- | --- |
| Business Critical Outage | Emergency | Systems Administration (Level 2) | SEV-A |
| Security Concern | Emergency | Systems Administration (Level 2) | SEV-A |
| Network Connectivity Issue | High | Systems Administration (Level 2) | SEV-B |
| Access / Permission Issue | High | Systems Administration (Level 2) | SEV-B |
| Password Reset | Normal | Help Desk (Level 1) | SEV-C |
| Software Installation | Normal | Help Desk (Level 1) | SEV-C |
| New Hire Onboarding | Normal | Help Desk (Level 1) | SEV-C |
| Equipment Request | Low | Help Desk (Level 1) | SEV-C |

## Priority Matrix and Escalation Path

| Priority | Example Issues | Target First Response | Target Resolution |
| --- | --- | --- | --- |
| Emergency | Suspected account compromise, critical outage | 15 min | 1 hour |
| High | DNS/domain connectivity outage, blocked file share permissions | 30 min | 4 hours |
| Normal | Password reset, software install, new hire account setup | 1 hour | 8 hours |
| Low | Standard equipment request, non-urgent questions | 4 hours | 24 hours |

Escalation follows three tiers:

`Help Desk (Level 1)` -> `Systems Administration (Level 2)` -> `IT Management`

Level 1 handles initial triage, basic fixes, and gathering diagnostic output before transferring or escalating a ticket to Level 2.
