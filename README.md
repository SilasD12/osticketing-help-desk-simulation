# osTicket Help Desk Lab

Home lab pairing an osTicket server with a Windows Server 2025 Active Directory environment ([Active-Directory-Lab-Environment](https://github.com/SilasD12/Active-Directory-Lab-Environment)). Built to practice frontline ticket triage, SLA routing, Active Directory administration, AGDLP file share troubleshooting, and Linux/Windows networking.

## Lab Stack

| Component | Setup |
| --- | --- |
| Ticketing Server | osTicket on a Debian 13 Incus container (`10.126.148.11`, Apache 2.4.66, PHP 8.2.30, MariaDB 12.2.2) |
| Domain Controller (`AD-1`) | Windows Server 2025 running AD DS, DNS, and DHCP (`company.local`, `192.168.100.5`) |
| File Server (`FS-01`) | Windows Server 2025 Core hosting SMB shares `\\FS-01\IT` and `\\FS-01\Finance` (`192.168.100.101`) |
| Client Machine (`LAB-PC`) | Windows 11 joined to `company.local` (`192.168.100.6` via DHCP) |
| Host | Linux running both Incus (`incusbr0`) and libvirt/KVM (`virbr1`) |

```text
[Debian 13 / osTicket] <--- incusbr0 (10.126.148.0/24) ---> [Linux Host Router]
                                                                    ^
                                                                    | virbr1 (192.168.100.0/24)
                                                                    v
                                     [AD-1 (DC)] + [FS-01 (SMB)] + [LAB-PC (Win 11)]
```

Full environment details are in [docs/environment.md](docs/environment.md).

## osTicket Setup

osTicket is configured around a two-tier support structure mapped to `company.local` accounts:

- **Departments:** Help Desk (Level 1) and Systems Administration (Level 2), managed by Silas Daley.
- **Staff & Users:** Level 1 (`Tom Brady`) and Level 2 (`Mike Smith`) agents from `Branch 1 (IT)`, supporting registered end users (`George Brown`, `Joe Burrow`, `Mary Jane`) from `Branch 2 (Finance)`.
- **SLA Plans:**
  - `SEV-A (Critical)`: 1-hour grace period, 24/7
  - `SEV-B (High)`: 4-hour grace period, 24/7
  - `SEV-C (Normal)`: 8-hour grace period, business hours
- **Help Topics:** 8 topics configured to auto-route tickets by priority, department, and SLA (for example, `Password Reset` goes to Level 1 under `SEV-C`, while `Security Concern` routes straight to Level 2 at Emergency / `SEV-A`).

See [docs/osticket-config.md](docs/osticket-config.md) for the full configuration, priority matrix, and escalation path.

## Core Ticket Scenarios

Five end-to-end tickets tied directly to `AD-1`, `FS-01`, `LAB-PC`, and the lab's PowerShell scripts:

| # | Ticket | SLA | Tier | Focus |
| --- | --- | --- | --- | --- |
| 1 | [Account Lockout & Password Reset (`#963597`)](tickets/ticket-01-account-lockout-password-reset.md) | SEV-C | L1 | Delegated ADUC unlock/reset, least-privilege check, forced password change on `LAB-PC` |
| 2 | [Shared Drive Access Denied (`\\FS-01\Finance`)](tickets/ticket-02-shared-drive-access-denied.md) | SEV-B | L1 -> L2 | SMB vs. NTFS ACLs, AGDLP group nesting, Kerberos token refresh |
| 3 | [New Hire Onboarding (`Daniel Ortiz`)](tickets/ticket-03-new-hire-onboarding.md) | SEV-C | L1 | `New-CompUsers.ps1`, OU placement, share access, GPO verification |
| 4 | [Workstation DNS & Domain Connectivity Failure](tickets/ticket-04-dns-connectivity-escalation.md) | SEV-B | L1 -> L2 | `ipconfig`, `nslookup`, SRV records, DHCP Option `006`, L1 -> L2 escalation |
| 5 | [Suspicious Failed Logons Alert](tickets/ticket-05-suspicious-logon-alert.md) | SEV-A | L2 | 1-hour SLA response, account disable, Security Event Logs (`4624`/`4625`) |

See [tickets/README.md](tickets/README.md) for the full breakdown and [tickets/template.md](tickets/template.md) for the ticket documentation template.

## Troubleshooting Highlight: Incus to libvirt Routing

Because the osTicket container runs on Incus (`10.126.148.0/24`) and the Windows VMs run on libvirt (`192.168.100.0/24`), the Windows VMs could not reach osTicket out of the box.

libvirt inserts `REJECT` rules into its `LIBVIRT_FWO` and `LIBVIRT_FWI` iptables chains for non-local traffic, and `firewalld` had no forwarding policy between its `libvirt` (`virbr1`) and `trusted` (`incusbr0`) zones. To fix it persistently:

1. Confirmed `net.ipv4.ip_forward = 1` on the Linux host.
2. Added bidirectional `firewalld` policies between the `libvirt` and `trusted` zones.
3. Inserted `ACCEPT` rules at the top of `LIBVIRT_FWO` and `LIBVIRT_FWI` ahead of libvirt's default `REJECT` rules.
4. Added a libvirt network hook (`/etc/libvirt/hooks/network`) so those iptables rules are re-applied automatically whenever libvirt recreates its chains on network restart.
5. Added persistent static routes on the Windows VMs sending `10.126.148.0/24` through `192.168.100.1`.

Full write-up in [docs/network-routing.md](docs/network-routing.md).

## Repository Layout

```text
├── README.md
├── docs/
│   ├── environment.md       # Host, container, AD OUs, and network diagram
│   ├── network-routing.md   # Incus <-> libvirt routing and firewall fix
│   └── osticket-config.md   # Departments, agents, users, SLAs, help topics, escalation
└── tickets/
    ├── README.md            # Ticket index and escalation overview
    ├── template.md          # Standard ticket documentation template
    ├── screenshots/         # Ticket execution and verification screenshots
    ├── ticket-01-account-lockout-password-reset.md
    ├── ticket-02-shared-drive-access-denied.md
    ├── ticket-03-new-hire-onboarding.md
    ├── ticket-04-dns-connectivity-escalation.md
    └── ticket-05-suspicious-logon-alert.md
```
