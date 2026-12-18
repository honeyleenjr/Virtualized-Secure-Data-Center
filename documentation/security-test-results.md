# Security Test Results

Methods: `ping`, `curl`, `nslookup`, Netcat, authenticated SQL queries, pfSense firewall logs.

## Original implementation — consolidated 17-test matrix (report)

| Test | Expected | Actual | Status |
|---|---|---|---|
| LAN → pfSense ICMP | Allow | Ping successful | PASS |
| LAN → pfSense HTTPS | Allow | HTTP 200 | PASS |
| pfSense → DMZ ICMP | Allow | Ping successful | PASS |
| DMZ local Apache HTTP | Allow | HTTP 200 | PASS |
| LAN → DMZ Apache HTTP | Allow | HTTP 200 | PASS |
| Simulated WAN → DMZ Apache | Allow | Apache welcome page displayed | PASS |
| LAN internal DNS resolution | Resolve | Correct internal IPs returned | PASS |
| LAN external DNS via BIND9 | Resolve | External domain resolved | PASS |
| LAN local MariaDB query | Allow | Record retrieved | PASS |
| DMZ → LAN MariaDB TCP 3306 | Authorized allow | Authenticated query successful | PASS |
| DMZ database system-table access (original layout, before DB separation) | Deny | Access denied | PASS |
| DMZ → LAN SSH TCP 22 | Deny | Connection blocked | PASS |
| DMZ → LAN DNS 53 | Deny | Firewall denial confirmed | PASS |
| DMZ → pfSense DNS 53 | Allow | Resolution successful | PASS |
| DMZ → external HTTP 80 | Deny | Firewall denial confirmed | PASS |
| WAN interface database port 3306 | Deny | Default-deny logs confirmed | PASS |
| WAN interface DNS 53/UDP | Deny | No response; denial not independently confirmed | **Inconclusive** |

**16 of 17 passed in the original implementation.** Targeted verification of the final four-VM architecture followed (next section) and is not part of this 17-test count. The WAN DNS test is inconclusive, not a pass: the query got no response, but no matching packets were seen in the pfSense WAN capture/logs, so enforcement could not be independently verified. The temporary forwarding rule was removed afterward. Direct routed WAN-to-LAN isolation was also not independently verified. Note the WAN 3306 result verifies WAN port blocking via logs, not a direct routed attempt to the internal database.

## Targeted verification — final four-VM architecture (post-review update)

From the DMZ web server (`ubuntu-dmz-web`):

- `nc` to MariaDB `192.168.20.30:3306` — connection succeeded; authenticated SQL query returned the test record. **PASS**
- `nslookup db.incs775.test 192.168.20.10` — timed out / unreachable, as expected. **PASS (denied)**
- `nc` to `192.168.20.30:22` (SSH) — timed out, as expected. **PASS (denied)**
- DMZ DNS via pfSense resolver `192.168.10.1` — external name resolved. **PASS**

DNS after the move: forward `db.incs775.test → 192.168.20.30` and reverse `192.168.20.30 → db.incs775.test` both succeeded, verified from separate servers; reverse for `192.168.20.10 → ns1.incs775.test` also succeeded.

Evidence: `../screenshots/dmz-connectivity-verification.png`, `../screenshots/dns-forward-reverse-lookup.png`, `../screenshots/pfsense-dmz-firewall-rules.png`.
