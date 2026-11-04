---
tags:
  - box
target:
status: todo
---
> [!recon] Target
> IP, OS and how you reach it.

## Ports

```bash
nmap -p- --min-rate 5000 -oA scans/all TARGET
nmap -p PORTS -sCV -oA scans/detail TARGET
```

## Checklist

- [ ] Full TCP scan
- [ ] UDP top 100
- [ ] Web: content discovery, technologies, vhosts
- [ ] SMB / LDAP / other services
- [ ] Foothold
- [ ] Privilege escalation
- [ ] Findings moved to the report

## Foothold

> [!exploit]
> Steps to reproduce.

> [!shell] Shell as

## Privilege escalation

> [!flag] user.txt

> [!flag] root.txt

## Credentials

> [!creds]
> | User | Password / hash | Where |
> | ---- | --------------- | ----- |
> |  |  |  |
