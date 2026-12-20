# Ticket 04: Workstation DNS & Domain Connectivity Failure (L1 -> L2 Escalation)

## Ticket Metadata

| Field | Value |
| --- | --- |
| **Requester** | George Brown (`george.brown@company.local`, Branch 2 / Finance) |
| **Workstation / Servers** | `LAB-PC.company.local` (`192.168.100.6`), `AD-1.company.local` (`192.168.100.5`) |
| **Help Topic** | Network Connectivity Issue |
| **Department** | Help Desk (Level 1) -> Systems Administration (Level 2) |
| **Assigned Agent** | Tom Brady (Level 1 triage) -> Mike Smith (Level 2 resolution) |
| **Priority / SLA** | High / SEV-B (4-hour 24/7) |

## User Report

> "I can't open `\\FS-01\Finance` or resolve internal hostnames from `LAB-PC`, and Group Policy updates are failing."

## Triage & Level 1 Diagnostics (`LAB-PC`)

- Ticket received under **High / SEV-B**.
- Level 1 (`Tom Brady`) ran baseline network and DNS checks on `LAB-PC`:

  ```powershell
  ipconfig /all
  ping 192.168.100.5
  nslookup company.local
  Resolve-DnsName _ldap._tcp.dc._msdcs.company.local -Type SRV
  ```

- **Finding:** `LAB-PC` can ping `192.168.100.5` by IP, so Layer 2/3 connectivity to `AD-1` is intact, but DNS resolution for `company.local` and AD SRV records fails because the NIC's DNS server is not pointing to `192.168.100.5` (e.g., static override or wrong DNS server).
- **Escalation:** Documented `ipconfig /all` and `nslookup` output in an internal note and escalated to **Systems Administration (Level 2)** (`Mike Smith`) to verify `AD-1` DHCP scope options and DNS service health.

## Level 2 Investigation & Fix (`AD-1` & `LAB-PC`)

1. **Verify DHCP scope options and DNS service on `AD-1`:**

   ```powershell
   Get-Service DNS, DHCPServer
   Get-DhcpServerv4Scope
   Get-DhcpServerv4OptionValue -ScopeId 192.168.100.0
   Get-DhcpServerv4Lease -ScopeId 192.168.100.0
   ```

   Confirmed `LAN-Clients` (`192.168.100.0/24`) is active and handing out Option `003` (`192.168.100.1`), Option `006` (`192.168.100.5`), and Option `015` (`company.local`).

2. **Restore DHCP-assigned DNS on `LAB-PC` and flush cache:**

   ```powershell
   Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ResetServerAddresses
   ipconfig /release
   ipconfig /renew
   ipconfig /flushdns
   ```

3. **Verify full domain and ticketing connectivity from `LAB-PC`:**

   ```powershell
   nslookup company.local
   Resolve-DnsName _ldap._tcp.dc._msdcs.company.local -Type SRV
   gpupdate /force
   Test-NetConnection FS-01.company.local -Port 445
   Test-NetConnection 10.126.148.11 -Port 80
   ```

## Closure Notes

- Documented root cause (client DNS pointing away from `192.168.100.5`), DHCP Option `006` verification on `AD-1`, and successful `gpupdate /force` + `\\FS-01\Finance` + `osTicket` checks.
- Closed within `SEV-B`.
