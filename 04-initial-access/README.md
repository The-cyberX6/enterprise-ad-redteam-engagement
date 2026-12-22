# Initial Access

## Finding: Credential Disclosure via LFI → SSH Foothold

**Description:** The LFI vulnerability in `test7.php` (see
`03-vulnerability-analysis`) exposed `/etc/passwd`, revealing a password
planted in the GECOS field of user `privilege`.
![Scan](10aScreenshot_2026-12-21_04_00_21.png)
**Exploitation:**
```
ssh privilege@192.168.80.10
Password: Admin@962
```

**Result:** Successful authentication. Shell access confirmed as user
`privilege` on host `192.168.80.10`.

```
privilege@ubuntu-virtual-machine:~$ whoami
privilege
```
![Scan](10bScreenshot_2026-12-21_04_01_40.png)
**ATT&CK Mapping:**
- T1552.001 — Unsecured Credentials: Credentials In Files
- T1078 — Valid Accounts

**Status:** Foothold established on the external host. Proceeding to
internal discovery to identify a pivot path into the internal network
(192.168.98.0/24).
