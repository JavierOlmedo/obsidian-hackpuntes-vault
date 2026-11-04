---
tags:
  - cheatsheet
  - linux
---
Quick checks after landing a shell. Used in [[Kraken - root]].

## First minute

```bash
id; hostname; uname -a
sudo -l
find / -perm -4000 -type f 2>/dev/null
cat /etc/crontab; ls -la /etc/cron.*
ss -tlnp
```

## Stable shell

```bash
python3 -c 'import pty; pty.spawn("/bin/bash")'
# Ctrl+Z
stty raw -echo; fg
export TERM=xterm
```

## Where passwords hide

- [k] Web app configs: `/var/www/*/config*.php`, `.env`
- [k] History files: `~/.bash_history`, `~/.mysql_history`
- [k] Backups: `*.bak`, `*.old`, `/opt`, `/var/backups`

> [!opsec]
> `linpeas.sh` is noisy. On a monitored host, run the checks above by hand first.
