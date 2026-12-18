# Firewall Rules (sanitized summary)

pfSense interfaces: WAN `10.0.2.15/24`, DMZ (OPT1) `192.168.10.1/24`, LAN `192.168.20.1/24`.

## NAT

- Simulated WAN HTTP: VirtualBox NAT forwards host `127.0.0.1:8081` → pfSense WAN `10.0.2.15:80`; pfSense port-forwards WAN TCP 80 → Apache `192.168.10.10:80`, with its associated WAN rule. Unmatched inbound traffic is blocked by default.

## DMZ (OPT1) rules, final

| Rule | Source | Destination | Port | State |
|---|---|---|---|---|
| Allow DMZ Web to LAN MariaDB | `192.168.10.10` | `192.168.20.30` | TCP 3306 | Enabled |
| Allow DMZ HTTP Package Downloads | `192.168.10.10` | Any | TCP 80 | **Disabled** after installation |
| Allow DMZ Web Server DNS | `192.168.10.10` | OPT1 address (pfSense) | TCP/UDP 53 | Enabled |
| Default deny | — | Unmatched | Any | Enforced |

Consequences verified by test/log: DMZ → internal DNS `192.168.20.10:53` denied, DMZ → LAN SSH denied, DMZ → external HTTP denied after hardening, WAN TCP 3306 blocked by default-deny (log-confirmed).

No credentials or exported firewall configuration are included.
