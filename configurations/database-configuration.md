# Database Configuration (sanitized summary)

MariaDB on the dedicated internal server `192.168.20.30` (final layout; originally co-hosted with DNS at `192.168.20.10` in the three-VM report).

- Server binds to its LAN address; listening on `192.168.20.30:3306` was verified with `ss`.
- Project database: `incs775_db` with a test-records table used for verification queries.
- Application account (`webuser`) is restricted to connections from the DMZ web server `192.168.10.10` only.
- Privileges are limited to `SELECT, INSERT, UPDATE, DELETE` on `incs775_db.*` — no global or administrative rights. Access to protected system tables from the DMZ account was tested and denied in the original implementation, before the database server separation; the same least-privilege grant shape was retained on the dedicated server.
- Network path is doubly restricted: pfSense allows only `192.168.10.10 → 192.168.20.30` TCP 3306 from the DMZ, and MariaDB authentication enforces the host restriction.
- Verified end to end: from the DMZ web server, Netcat to `192.168.20.30:3306` succeeded and an authenticated query returned the test record; SSH to the database server from the DMZ timed out.

Example shape only (no real credential):

```sql
-- illustrative, password intentionally omitted
GRANT SELECT, INSERT, UPDATE, DELETE
  ON incs775_db.*
  TO 'webuser'@'192.168.10.10';
```
