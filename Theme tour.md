---
tags:
  - hackpuntes
aliases:
  - Cheat sheet of the theme
---
Every element of the Hackpuntes theme on one page. Switch to *Reading view* and back to compare, and change the palette in *Style Settings* to see them all recolor.

## Callouts for pentest notes

Write `> [!type] Title` and the callout gets its own icon and color.

> [!recon] Recon: `> [!recon]` or `> [!enum]`
> Open ports, services and versions.

> [!vuln] Vulnerability: `> [!vuln]` or `> [!finding]`
> What is broken and where. Add a severity tag: #high

> [!exploit] Exploit: `> [!exploit]`
> Payloads and the exact steps to reproduce.

> [!shell] Shell: `> [!shell]`
> How you got a shell and as which user.

> [!creds] Credentials: `> [!creds]` or `> [!credentials]`
> Users, passwords, hashes and tokens.

> [!flag] Flag: `> [!flag]`
> `user.txt`, `root.txt` and proof screenshots.

> [!loot] Loot: `> [!loot]`
> Files and data taken from the target.

> [!opsec] OPSEC: `> [!opsec]`
> Noise, detections and what to avoid.

Obsidian's own callouts still work and follow the theme: `[!note]`, `[!tip]`, `[!warning]`, `[!danger]`…

> [!note]
> A plain note uses the accent color of the palette.

## Severity tags

Tags named after a severity become colored pills: #critical #high #medium #low #info

In Spanish too: #critica #alta #media #baja

## Checkboxes

- [x] Done
- [/] In progress
- [ ] To do
- [!] Important, a finding
- [?] To check
- [>] Forwarded, for later
- [<] Scheduled
- [-] Cancelled or out of scope
- [k] Key, credentials found
- [l] Location, a host
- [i] Info
- [I] Idea
- [*] Star
- [b] Bookmark
- [f] Fire, critical
- [w] Win
- [u] Up
- [d] Down
- [p] Pro
- [c] Con
- [S] Money, bounty
- ["] Quote

## Code

Inline code like `nmap -sCV` and keys like <kbd>Ctrl</kbd> + <kbd>C</kbd>.

```bash
# Full TCP scan, then scripts and versions on the open ports
nmap -p- --min-rate 5000 -oA scans/all 10.10.11.42
nmap -p 22,80,445 -sCV -oA scans/detail 10.10.11.42
```

```python
import requests

r = requests.post("http://10.10.11.42/login", data={"username": "admin' OR 1=1-- -", "password": "x"})
print(r.status_code, len(r.text))
```

```powershell
Get-ADUser -Filter * -Properties ServicePrincipalName | Where-Object ServicePrincipalName
```

Turn on *Code blocks as terminal windows* in Style Settings for a title bar with the three window buttons.

## Diagrams

```mermaid
flowchart LR
    A[Recon] --> B{Web on 80}
    B -->|SQLi| C[Admin panel]
    C --> D((Shell as www-data))
    D --> E[Backup script]
    E --> F((root))
```

## Text

**Bold**, *italic*, ==highlight==, ~~strikethrough~~, [[Start here|internal link]] and [external link](https://hackpuntes.com).

> A quote looks like this.

| Port | Service | Version |
| ---- | ------- | ------- |
| 22 | ssh | OpenSSH 9.6 |
| 80 | http | nginx 1.24 |
| 445 | smb | Samba 4.19 |

---

Box drawing for tool output:

```text
├── etc
│   └── backup.sh
└── home
    └── svc_backup
```
