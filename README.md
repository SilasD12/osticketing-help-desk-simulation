# osTicket Help Desk Lab

Home lab setup combining osTicket with a Windows Server 2025 Active Directory domain and a domain-joined Windows 11 client. Built to practice frontline ticket triage, SLA routing, Active Directory administration, and Windows/Linux troubleshooting.

## Lab Stack

| Component | Setup |
| --- | --- |
| Ticketing Server | osTicket on a Debian 13 Incus container (`10.126.148.11`, Apache 2.4.66, PHP 8.2.30, MariaDB 12.2.2) |
| Domain Controller | Windows Server 2025 running Active Directory (`homelab.local`) on libvirt (`192.168.100.0/24`) |
| Client Machine | Windows 11 Pro joined to `homelab.local` on libvirt (`192.168.100.0/24`) |
| Host | Linux running both Incus (`incusbr0`) and libvirt/KVM (`virbr1`) |

```text
[Debian 13 / osTicket] <--- incusbr0 (10.126.148.0/24) ---> [Linux Host Router]
                                                                    ^
                                                                    | virbr1 (192.168.100.0/24)
                                                                    v
                                             [Win Server 2025 DC] + [Windows 11 Pro]
```

Full specs and Active Directory OU/user details are in [docs/environment.md](docs/environment.md).

## osTicket Setup

osTicket is set up around a two-tier support structure mapped to `homelab.local` accounts:

- **Departments:** Help Desk (Level 1) managed by Oliver Brown, and Systems Administration (Level 2) managed by Emma Stone.
- **Staff & Users:** 4 support agents split across Level 1 and Level 2, and 7 registered end users from the Accounting and Management OUs.
- **SLA Plans:**
  - `SEV-A (Critical)`: 1-hour grace period, 24/7
  - `SEV-B (High)`: 4-hour grace period, 24/7
  - `SEV-C (Normal)`: 8-hour grace period, business hours
- **Help Topics:** 8 topics configured to auto-route tickets by priority, department, and SLA (for example, `Password Reset` goes to Level 1 under `SEV-C`, while `Security Concern` routes straight to Level 2 at Emergency / `SEV-A`).

See [docs/osticket-config.md](docs/osticket-config.md) for the full configuration, priority matrix, and escalation path.

## Troubleshooting Highlight: Incus to libvirt Routing

Because the osTicket container ran on Incus (`10.126.148.0/24`) and the Windows VMs ran on libvirt (`192.168.100.0/24`), the Windows VMs could not reach osTicket out of the box.

libvirt inserts `REJECT` rules into its `LIBVIRT_FWO` and `LIBVIRT_FWI` iptables chains for non-local traffic, and `firewalld` had no forwarding policy between its `libvirt` (`virbr1`) and `trusted` (`incusbr0`) zones. To fix it persistently:

1. Confirmed `net.ipv4.ip_forward = 1` on the Linux host.
2. Added bidirectional `firewalld` policies between the `libvirt` and `trusted` zones.
3. Inserted `ACCEPT` rules at the top of `LIBVIRT_FWO` and `LIBVIRT_FWI` ahead of libvirt's default `REJECT` rules.
4. Added a libvirt network hook (`/etc/libvirt/hooks/network`) so those iptables rules are re-applied automatically whenever libvirt recreates its chains on network restart.
5. Added persistent static routes on both Windows VMs sending `10.126.148.0/24` through `192.168.100.1`.

Full write-up in [docs/network-routing.md](docs/network-routing.md).

## Ticket Workflows

Ten standard help desk scenarios were mapped across `SEV-A`, `SEV-B`, and `SEV-C` to exercise ticket intake from the Windows 11 client, Level 1 triage, Active Directory/Windows troubleshooting, and Level 1 -> Level 2 escalation:

- **Account & Access:** password reset/unlock, new hire onboarding, VPN group approval, shared drive NTFS/share permissions
- **Workstation & Services:** software installation, Print Spooler recovery, Outlook sync/DNS checks, NIC/DNS connectivity
- **Escalation & Security:** recurring BSOD escalation from Level 1 to Level 2, suspicious logon investigation (`4624`/`4625` security logs) under a 1-hour SLA

See [tickets/README.md](tickets/README.md) for the scenario matrix, routing breakdown, and troubleshooting workflows.

## Repository Layout

```text
├── README.md
├── docs/
│   ├── environment.md       # Host, container, AD OUs, and network diagram
│   ├── network-routing.md   # Incus <-> libvirt routing and firewall fix
│   └── osticket-config.md   # Departments, agents, users, SLAs, help topics, escalation
└── tickets/
    ├── README.md            # Support scenarios, SLA routing, and troubleshooting workflows
    └── template.md          # Standard ticket documentation template
```
