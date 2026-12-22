# Internal Discovery

## Pivot Host Confirmation
Enumeration of the compromised host (192.168.80.10) revealed it is
dual-homed:
- `ens32` — 192.168.80.10 (external segment)
- `ens34` — 192.168.98.15 (internal segment)

This confirms the foothold host serves as the pivot point between the
external and internal networks.
![Scan](11Screenshot_2026-12-22_03_31_23.png)

## Privilege Note
`sudo -l` showed the `privilege` user has unrestricted sudo rights
(`(ALL : ALL) ALL`), granting full root access on this host.
![Scan](11aScreenshot_2026-12-22_03_39_00.png)

## Recovered Credentials
Web application database credentials found in `/var/www/html/config.php`:
```
root : Web!@#$%   (MySQL, database: pro)
```
![Scan](11bScreenshot_2026-12-22_03_42_49.png)

## Internal Network Sweep
From the pivot host, a ping sweep of 192.168.98.0/24 identified:
- `192.168.98.2` — alive (TTL 128, indicating Windows)
- `192.168.98.15` — the pivot host itself
![Scan](11cScreenshot_2026-12-22_03_58_40.png)

## Domain Controller Identification
Port checks against 192.168.98.2 confirmed all core Active Directory
service ports open:
```
53 (DNS), 88 (Kerberos), 135 (RPC), 139 (NetBIOS), 389 (LDAP),
445 (SMB), 464 (Kerberos password change), 636 (LDAPS),
3268/3269 (Global Catalog), 5985 (WinRM)
```
![Scan](11cScreenshot_2026-12-22_03_58_40.png)
**Conclusion:** 192.168.98.2 is confirmed as the Domain Controller.

**ATT&CK Mapping:** T1018 (Remote System Discovery), T1046 (Network Service Discovery), T1552.001 (Unsecured Credentials: Credentials In Files)
