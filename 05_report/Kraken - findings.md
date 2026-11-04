---
tags:
  - box
  - report
target: 10.10.11.42
status: draft
---
Summary of the [[Kraken - recon|Kraken]] box, ready to move into the report.

| # | Finding | Severity | Where |
| - | ------- | -------- | ----- |
| 1 | SQL injection in the login | #critical | `/login.php` |
| 2 | Unrestricted file upload | #high | `/admin/upload.php` |
| 3 | Password reused across services | #high | `svc_backup` |
| 4 | Wildcard injection in a root script | #high | `/opt/backup.sh` |
| 5 | Anonymous SMB share | #medium | `//kraken/public` |
| 6 | Server versions in headers | #low | nginx, PHP |
| 7 | `robots.txt` reveals `/backups` | #info | `/robots.txt` |

## 1. SQL injection in the login #critical

> [!vuln] Description
> The `username` parameter of `/login.php` is concatenated into a SQL query, which could allow a malicious user to log in as any user and read the database.

> [!exploit] Proof of concept
> `username=admin' OR 1=1-- -` logs in as `admin`. See [[Kraken - web#Login]].

> [!tip] Recommendation
> Use parameterized queries and limit the privileges of the database user.

## 2. Unrestricted file upload #high

> [!vuln] Description
> The extension check only runs in the browser, so an administrator could upload and run PHP code on the server.

> [!tip] Recommendation
> Validate the type on the server, store uploads outside the web root and never run them.

## Report checklist

- [x] Findings with severity
- [/] Screenshots
- [ ] Executive summary
- [ ] CVSS vectors
- [S] Bounty or invoice

#report
