# Cross-Network Routing (Incus to libvirt)

While building the lab, the Windows VMs on libvirt could not reach the osTicket container running in Incus because each virtualization tool manages its own isolated virtual bridge and firewall rules.

## Networks

| Side | Virtualization | Bridge | Subnet | Firewalld Zone |
| --- | --- | --- | --- | --- |
| osTicket server | Incus | `incusbr0` | `10.126.148.0/24` (`10.126.148.11`) | `trusted` |
| Windows DC & Client | libvirt / KVM | `virbr1` | `192.168.100.0/24` (GW `192.168.100.1`) | `libvirt` |

## What Blocked Traffic

Two separate things were dropping forwarded packets between the bridges:

1. **libvirt iptables rules:** libvirt automatically inserts `REJECT` rules into its `LIBVIRT_FWO` and `LIBVIRT_FWI` chains for forwarded traffic outside the libvirt subnet.
2. **firewalld zone isolation:** There was no firewalld policy permitting forwarding between the `libvirt` zone (`virbr1`) and the `trusted` zone (`incusbr0`).

## Fix

1. **Checked kernel IP forwarding** on the Linux host to make sure `net.ipv4.ip_forward = 1` was enabled.
2. **Added bidirectional firewalld policies** allowing forwarded traffic between the `libvirt` and `trusted` zones.
3. **Inserted `ACCEPT` rules at the top of `LIBVIRT_FWO` and `LIBVIRT_FWI`** so traffic between `192.168.100.0/24` and `10.126.148.0/24` matches before hitting libvirt's default `REJECT` rules.
4. **Added a libvirt network hook (`/etc/libvirt/hooks/network`)** to re-insert those `ACCEPT` rules automatically whenever libvirt starts or restarts its virtual network, since libvirt rebuilds its iptables chains on restart.
5. **Added persistent static routes on both Windows VMs** routing `10.126.148.0/24` through the libvirt gateway (`192.168.100.1`).

## Traffic Path

```text
Windows 11 VM (192.168.100.x)
  -> static route for 10.126.148.0/24 via 192.168.100.1
  -> Linux host (virbr1 / libvirt zone)
  -> LIBVIRT_FWO ACCEPT rule + firewalld libvirt->trusted policy
  -> Linux host (incusbr0 / trusted zone)
  -> osTicket container (10.126.148.11)
```

Return traffic follows the reverse path through `LIBVIRT_FWI` and the `trusted` -> `libvirt` firewalld policy.
