# Lab Environment

Everything runs on a single Linux host using Incus for the osTicket container and libvirt/KVM for the Windows VMs.

## Network Layout

```text
                        Linux Host (Router / Firewall)
                 +------------------------------------------+
                 |  incusbr0                 virbr1         |
                 |  10.126.148.0/24          192.168.100.1  |
                 +---------+----------------------+---------+
                           |                      |
              Incus Bridge |                      | libvirt NAT/Bridge
                           |                      | (192.168.100.0/24)
                           v                      +----------------------+
              +------------------------+          |                      |
              |  osTicket Container    |          v                      v
              |  Debian 13             |  +---------------+      +---------------+
              |  10.126.148.11         |  | Win Server    |      | Windows 11    |
              |  Apache / PHP / MariaDB|  | 2025 (AD DC)  |      | Pro (Client)  |
              +------------------------+  | homelab.local |      | Domain-joined |
                                          +---------------+      +---------------+
```

Because the Incus container and libvirt VMs sit on separate virtual bridges, the host is configured to route between `10.126.148.0/24` and `192.168.100.0/24`. See [network-routing.md](network-routing.md) for how that was set up.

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

## Active Directory (`homelab.local`)

Windows Server 2025 acts as the domain controller for `homelab.local`. Users are split into three Organizational Units:

| OU | Users |
| --- | --- |
| Accounting | Alice Smith, Diana Prince, Jack Smart |
| Management | Bob Jones, Jane Doe, John Smith, Mark Strong |
| IT Department | Emma Stone, Oliver Brown |

## Client Workstation

Windows 11 Pro joined to `homelab.local`. Used to log in as standard domain users and submit tickets to osTicket over the internal network (`http://10.126.148.11`), as well as test troubleshooting steps from the end-user side.
