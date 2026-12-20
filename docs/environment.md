# Lab Environment

Everything runs on a single Linux host using Incus for the osTicket container and libvirt/KVM for the Windows VMs. The Windows domain is documented in full in the companion repository: [Active-Directory-Lab-Environment](https://github.com/SilasD12/Active-Directory-Lab-Environment).

## Network Layout

```text
                         Linux Host (Router / Firewall)
                  +-------------------------------------------+
                  |  incusbr0                  virbr1         |
                  |  10.126.148.0/24           192.168.100.1  |
                  +---------+-----------------------+---------+
                            |                       |
               Incus Bridge |                       | libvirt Isolated Network
                            |                       | (192.168.100.0/24)
                            v                       +--------------------+--------------------+
               +------------------------+           |                    |                    |
               |  osTicket Container    |           v                    v                    v
               |  Debian 13             |   +---------------+    +---------------+    +---------------+
               |  10.126.148.11         |   | AD-1          |    | FS-01         |    | LAB-PC        |
               |  Apache / PHP / MariaDB|   | Win Srv 2025  |    | Win Srv 2025  |    | Windows 11    |
               +------------------------+   | 192.168.100.5 |    | 192.168.100.101    | 192.168.100.6 |
                                            | AD/DNS/DHCP   |    | SMB Shares    |    | Domain Client |
                                            +---------------+    +---------------+    +---------------+
```

Because the Incus container and libvirt VMs sit on separate virtual bridges, the host routes traffic between `10.126.148.0/24` and `192.168.100.0/24`. See [network-routing.md](network-routing.md) for the firewall and static route configuration.

## osTicket Host (Incus Container)

| Component | Value |
| --- | --- |
| OS | Debian 13 |
| vCPUs | 2 |
| RAM | 1 GiB |
| Disk | 10 GiB |
| IP Address | `10.126.148.11` |
| Web Server | Apache/2.4.66 |
| PHP | 8.2.30 |
| Database | MariaDB 12.2.2 (`12.2.2-MariaDB-deb13`) |

## Active Directory (`company.local` / `COMPANY`)

`AD-1.company.local` (`192.168.100.5`) runs AD DS, DNS, and DHCP (`LAN-Clients` scope `192.168.100.6 - .100`). `FS-01.company.local` (`192.168.100.101`) hosts the departmental SMB shares using AGDLP group nesting (`SG_B1_IT` -> `DL-Share-IT-RW` -> `\\FS-01\IT`; `SG_B2_Finance` -> `DL-Share-Finance-RW` -> `\\FS-01\Finance`).

| OU Path | Security Group | Users (`SamAccountName`) |
| --- | --- | --- |
| `CompanySites/Branch 1/Users` (IT) | `SG_B1_IT` | Silas Daley (`silas.daley`), Mike Smith (`mike.smith`), Tom Brady (`tom.brady`) |
| `CompanySites/Branch 2/Users` (Finance) | `SG_B2_Finance` | George Brown (`george.brown`), Joe Burrow (`joe.burrow`), Mary Jane (`mary.jane`) |

## Client Workstation (`LAB-PC`)

`LAB-PC.company.local` (`192.168.100.6` via DHCP from `AD-1`) is a domain-joined Windows 11 workstation used to sign in as standard Finance or IT users, submit tickets to `http://10.126.148.11/`, and verify fixes (logons, SMB share access, DNS resolution, and GPO enforcement).
