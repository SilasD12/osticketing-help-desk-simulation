# osTicket Configuration

Configuration for departments, staff agents, end users, SLA plans, help topics, and escalation tiers inside osTicket.

## Departments

| Department | Manager | Scope |
| --- | --- | --- |
| Help Desk (Level 1) | Oliver Brown | Frontline triage, password resets, account unlocks, software installs, general troubleshooting |
| Systems Administration (Level 2) | Emma Stone | Escalated issues, Active Directory administration (users, OUs, GPOs), network and permissions problems, security alerts |

## Agents

| Agent | Role | Department |
| --- | --- | --- |
| Oliver Brown | Manager | Help Desk (Level 1) |
| May Fitz | Help Desk Support | Help Desk (Level 1) |
| Emma Stone | Manager | Systems Administration (Level 2) |
| Sarah Baker | System Administrator | Systems Administration (Level 2) |

## Registered End Users

End users registered in osTicket map to accounts in the `homelab.local` Active Directory domain:

| User | OU | Email |
| --- | --- | --- |
| Alice Smith | Accounting | `alicesmith@homelab.local` |
| Diana Prince | Accounting | `dianaprince@homelab.local` |
| Jack Smart | Accounting | `jacksmart@homelab.local` |
| Bob Jones | Management | `bobjones@homelab.local` |
| Jane Doe | Management | `janedoe@homelab.local` |
| John Smith | Management | `johnsmith@homelab.local` |
| Mark Strong | Management | `markstrong@homelab.local` |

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
| High | Network outage, broken file share permissions blocking work | 30 min | 4 hours |
| Normal | Password reset, software install, new hire account setup | 1 hour | 8 hours |
| Low | Standard equipment request, non-urgent questions | 4 hours | 24 hours |

Escalation follows three tiers:

`Help Desk (Level 1)` -> `Systems Administration (Level 2)` -> `Management`

Level 1 handles initial triage, basic fixes, and gathering logs/details before transferring or escalating a ticket to Level 2.
