# DNS Configuration (sanitized summary)

BIND9 on the internal DNS server `192.168.20.10`, zone `incs775.test`.

## Settings

| Item | Setting |
|---|---|
| Upstream forwarder | `192.168.20.1` (pfSense) |
| Forwarding mode | Forward only |
| Recursive access | Localhost and `192.168.20.0/24` only |
| LAN resolver | `192.168.20.10`, search domain `incs775.test` |

## Records (final four-VM layout)

| Record | Type | Address |
|---|---|---|
| `ns1.incs775.test` | A | `192.168.20.10` |
| `lan.incs775.test` | A | `192.168.20.10` |
| `db.incs775.test` | A | `192.168.20.30` |
| `web.incs775.test` | A | `192.168.10.10` |

Reverse lookups verified: `192.168.20.30 → db.incs775.test`, `192.168.20.10 → ns1.incs775.test`. (In the original three-VM report, `db` pointed to `192.168.20.10` because MariaDB shared the DNS server; it was updated when the database moved.)

Configuration and zone were validated with `named-checkconf -z` and `named-checkzone` without errors. Internal and external resolution were verified after configuration and service restart, and persistence was verified after a documented full reboot of the original LAN server (resolver settings intact; internal and external names resolved through BIND9 after restart). Direct DMZ queries to the internal DNS server are blocked by pfSense; the DMZ resolves through the pfSense resolver instead.
