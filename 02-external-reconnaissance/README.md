# External Reconnaissance

## Host Discovery
Command: `nmap -sn 192.168.80.0/24`
Result: 1 live host identified — `192.168.80.10`

![Host Discovery Scan](1Screenshot_2026-12-21_03_11_39.png)

## Port Scan
Command: `nmap -p- -T4 192.168.80.10`
Result:
```
22/tcp open  ssh
80/tcp open  http
```
![Port Discovery Scan](2Screenshot_2026-12-21_03_14_04.png)

## Service Enumeration
Command: `nmap -sC -sV -p22,80 192.168.80.10`
Result:
- `22/tcp` — OpenSSH 8.2p1 (Ubuntu Linux)
- `80/tcp` — Apache httpd 2.4.41 (Ubuntu), page title "Cyber WareFare Labs"
![service Discovery Scan](3Screenshot_2026-12-21_03_15_23.png)

## Web Content Discovery
Command: `gobuster dir -u http://192.168.80.10 -w /usr/share/wordlists/dirb/common.txt -x php,txt,html`

Key paths identified:
- `index.php`, `registration.php` — authentication
- `add.php`, `career.php`, `report.php` — authenticated app functions
- `test7.php` — LinkedIn URL submission (found via `career.php` source)
- `sam.txt`, `config.php` — static/misc files
![ Scan](5aScreenshot_2026-12-21_03_26_31.png) 
![Scan](5bScreenshot_2026-12-21_03_28_12.png)

**ATT&CK Mapping:** T1595 (Active Scanning), T1046 (Network Service Discovery), T1087 (Account Discovery)
