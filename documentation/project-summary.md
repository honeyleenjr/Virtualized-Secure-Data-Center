# Project Summary

- **Course:** INCS 775 – Data Center Security
- **Program:** Master of Science in Cybersecurity
- **Completed:** December 2026; demonstrated December 17, 2026
- **Type:** Graduate academic lab, not a production deployment

## Evolution: three VMs to four

The submitted report's design placed MariaDB and BIND9 together on one internal LAN server (`192.168.20.10`). After the professor's one-on-one review, MariaDB was moved to a dedicated internal server (`192.168.20.30`, `db.incs775.test`), DNS records were updated, the pfSense DMZ rule destination was changed to the new database address, and connectivity/security tests were re-run from the DMZ. Final inventory:

1. pfSense firewall — WAN `10.0.2.15`, DMZ `192.168.10.1`, LAN `192.168.20.1`
2. DMZ Apache web server — `192.168.10.10`
3. Internal BIND9 DNS server — `192.168.20.10`
4. Internal MariaDB server — `192.168.20.30`

## What was built

- WAN/DMZ/LAN segmentation with VirtualBox internal networks and pfSense as the only inter-zone path.
- Static addressing, NAT publication of DMZ HTTP only, stateful service-specific rules, default-deny.
- Internal forward/reverse DNS (`incs775.test`) with external forwarding through pfSense.
- Host-restricted, least-privilege database account for the DMZ web server.
- Hardening: temporary DMZ outbound HTTP disabled after installation; default firewall admin password replaced.
- Verification with ping/curl/nslookup/Netcat/SQL and firewall logs — see `security-test-results.md`.
