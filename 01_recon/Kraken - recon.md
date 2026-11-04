---
tags:
  - box
  - linux
target: 10.10.11.42
status: done
---
Fictional Linux box used as an example. Next step: [[Kraken - web]].

## Ports

```bash
nmap -p- --min-rate 5000 -oA scans/all 10.10.11.42
nmap -p 22,80,445 -sCV -oA scans/detail 10.10.11.42
```

```text
PORT    STATE SERVICE     VERSION
22/tcp  open  ssh         OpenSSH 9.6p1 Ubuntu
80/tcp  open  http        nginx 1.24.0
445/tcp open  netbios-ssn Samba smbd 4.19
```

> [!recon] Attack surface
> - **80**: "Kraken Portal", a login form and a `/backups` path in `robots.txt`
> - **445**: anonymous login allowed, share `public`
> - **22**: only useful once we have credentials

## Checklist

- [x] Full TCP scan
- [x] Scripts and versions on open ports
- [/] UDP top 100
- [x] Web: `robots.txt`, headers, technologies
- [l] Add `kraken.lab` to `/etc/hosts`
- [x] SMB: anonymous shares
- [?] Virtual hosts on `kraken.lab`
- [-] SNMP (port closed)

## SMB

```bash
smbclient -N -L //10.10.11.42
smbclient -N //10.10.11.42/public -c 'recurse; ls'
```

> [!loot] Share `public`
> `notes.txt` mentions a user **svc_backup** and a nightly backup job.

#recon
