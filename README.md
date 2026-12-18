# Virtualized Secure Data Center

Design, implementation, and security verification of a virtualized data center infrastructure using Oracle VM VirtualBox, pfSense, Ubuntu Server, Apache, BIND9, and MariaDB.

> **Graduate academic lab** — INCS 775, Data Center Security, Master of Science in Cybersecurity. Completed December 2026 and demonstrated to the professor on December 17, 2026. This is a controlled lab environment, not a production enterprise deployment.

![Network architecture](architecture/network-diagram.png)

## Objectives

- Segment a virtualized infrastructure into WAN, DMZ, and internal LAN zones.
- Publish only the DMZ web service to simulated external access.
- Keep DNS and database services on dedicated internal servers.
- Permit only the specific DMZ-to-database flow the application needs.
- Verify allowed and denied paths with connectivity tests and firewall logs.

## Final architecture (four VMs)

The original report described three VMs, with MariaDB and BIND9 sharing the LAN server. Following the professor's one-on-one review, the final implementation separates them onto dedicated servers — four VMs total. This repository documents the final architecture.

| VM / role | Platform | Address | Notes |
|---|---|---|---|
| pfSense firewall | pfSense CE 2.9.0 | WAN `10.0.2.15`, DMZ `192.168.10.1`, LAN `192.168.20.1` | Gateway for DMZ/LAN; NAT and stateful rules |
| DMZ web server | Ubuntu Server, Apache HTTP | `192.168.10.10` (`web.incs775.test`) | Only service published externally |
| Internal DNS server | Ubuntu Server, BIND9 | `192.168.20.10` (`ns1.incs775.test`) | Zone `incs775.test`, forward + reverse |
| Internal database server | Ubuntu Server, MariaDB | `192.168.20.30` (`db.incs775.test`) | Dedicated post-review server |

Internal DNS domain: `incs775.test`. Simulated WAN access used VirtualBox NAT port forwarding — host TCP 8081 (`127.0.0.1:8081`) → pfSense WAN TCP 80 — then pfSense NAT to Apache at `192.168.10.10:80`. Both LAN servers sit on the same LAN segment (`192.168.20.0/24`) behind pfSense; DMZ-to-database traffic is routed through pfSense, never direct. Remote administration used SSH (OpenSSH) and Windows PowerShell from the host side; SSH from the DMZ into the LAN is denied.

## Technologies

Oracle VM VirtualBox · pfSense Firewall · Ubuntu Server · Apache HTTP Server · BIND9 DNS · MariaDB · OpenSSH · Windows PowerShell

## Implementation summary

- Static IPv4 addressing on all servers for predictable firewall enforcement.
- VirtualBox internal networks isolate the DMZ (`192.168.10.0/24`) and LAN (`192.168.20.0/24`); pfSense controls all inter-zone traffic.
- NAT port forwarding publishes DMZ HTTP only.
- BIND9 serves the internal `incs775.test` forward zone and reverse lookups, forwards external queries through pfSense (`192.168.20.1`, forward-only), and restricts recursion to localhost and the LAN.
- MariaDB listens on the dedicated database server; the application account is host-restricted to the DMZ web server (`192.168.10.10`) with `SELECT, INSERT, UPDATE, DELETE` on the project database only — no global/admin rights. System-table access from the DMZ account was verified denied in the original implementation, before the database was separated onto its dedicated server.
- Temporary outbound HTTP permission used for package installation in the DMZ was disabled after setup; the default pfSense administrator password was replaced.

## Security controls

| Source | Destination | Service | Policy |
|---|---|---|---|
| WAN (simulated) | DMZ web server | TCP 80 | Allow via NAT port forwarding |
| WAN | Internal LAN | Any | Default deny |
| LAN | DMZ web server | TCP 80 | Allow |
| LAN | Internal DNS | TCP/UDP 53 | Allow |
| LAN | MariaDB | TCP 3306 | Authorized access |
| DMZ web server | MariaDB `192.168.20.30` | TCP 3306 | Allow, restricted |
| DMZ | Internal DNS `192.168.20.10` | TCP/UDP 53 | Deny |
| DMZ | LAN SSH | TCP 22 | Deny |
| DMZ | pfSense DNS resolver | TCP/UDP 53 | Allow |
| DMZ | External HTTP | TCP 80 | Deny (temporary install rule disabled) |
| DMZ | Other unmatched | Any | Default deny |

Principles applied: network segmentation, least privilege, defense in depth, default-deny.

## Testing results

Verification used `ping`, `curl`, `nslookup`, Netcat (`nc`), authenticated SQL queries, and pfSense firewall logs. In the original implementation's consolidated matrix, **16 of 17 tests passed**, followed by targeted verification of the final four-VM architecture (below). The WAN DNS restriction test was **inconclusive**: no DNS response was received, but no corresponding packets appeared in the pfSense WAN capture or logs, so firewall enforcement could not be independently confirmed. Direct routed WAN-to-LAN isolation was likewise not independently verified; the default-deny policy remained in place. Full detail: [documentation/security-test-results.md](documentation/security-test-results.md).

Targeted post-review verification on the final four-VM layout confirmed from the DMZ web server: MariaDB `192.168.20.30:3306` connection and authenticated query succeeded; internal DNS `192.168.20.10:53` was unreachable, as expected; SSH `192.168.20.30:22` was unreachable, as expected. Forward and reverse DNS for `db.incs775.test` ↔ `192.168.20.30` succeeded.

![DMZ connectivity verification](screenshots/dmz-connectivity-verification.png)

![pfSense DMZ firewall rules](screenshots/pfsense-dmz-firewall-rules.png)

## Challenges and lessons learned

- **Cloning side effects:** the cloned DMZ server initially kept the LAN hostname/addressing; hostname, adapter, and Netplan settings had to be corrected to the DMZ identity.
- **DNS forwarding:** external resolution initially returned `SERVFAIL` until BIND9 was configured to forward through pfSense with restricted recursion; persistence was verified after a documented full reboot of the original LAN server (internal and external resolution intact after restart).
- **NAT test interpretation:** a Windows TCP test initially reflected the local VirtualBox NAT listener, not end-to-end access — firewall logs were needed to prove WAN TCP 3306 was actually blocked.
- **Balancing access and exposure:** temporary install-time HTTP access was removed and re-tested so required services stayed up without leaving the DMZ open.
- **Evidence discipline:** a no-response result is not proof of blocking without packets/logs — hence the honestly inconclusive WAN DNS test.

## Repository contents

- [architecture/network-diagram.png](architecture/network-diagram.png) — final four-VM diagram
- [documentation/project-summary.md](documentation/project-summary.md)
- [documentation/security-test-results.md](documentation/security-test-results.md)
- [configurations/firewall-rules.md](configurations/firewall-rules.md)
- [configurations/dns-configuration.md](configurations/dns-configuration.md)
- [configurations/database-configuration.md](configurations/database-configuration.md)
- [screenshots/](screenshots/) — selected sanitized evidence

The original academic report, VM disks/snapshots, installation images, credentials, and personal identifiers are intentionally not included.
