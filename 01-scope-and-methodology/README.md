# Scope and Methodology

## Scope

**In-Scope:**
- External/DMZ segment: 192.168.80.0/24
- Internal corporate network: 192.168.98.0/24
- VPN access network: 10.10.200.0/24 (attacker infrastructure only — not a target)

**Out-of-Scope:**
- Any system or network outside the CyberWarfare Labs provisioned environment
- Denial-of-service style attacks
- Social engineering of real individuals (not applicable — fully synthetic environment)

**Objective:** Simulate an external attacker achieving a foothold on the
perimeter and pivoting to full Active Directory compromise.

**Rules of Engagement:**
- Testing conducted within an isolated, authorized training lab
- Engagement window: [start date] – [end date]
- All actions logged and documented for reporting purposes

## Methodology

This assessment follows the **Penetration Testing Execution Standard (PTES)**
phases, with every technique mapped to the **MITRE ATT&CK** framework.

| Phase | Objective |
|---|---|
| 1. Pre-Engagement | Scope definition, rules of engagement |
| 2. Reconnaissance & Enumeration | External network and service discovery |
| 3. Vulnerability Analysis | Identify and validate exploitable weaknesses |
| 4. Initial Access | Establish authorized foothold on the external host |
| 5. Internal Discovery | Enumerate the internal network from the foothold |
| 6. Active Directory Assessment | Map users, groups, ACLs, trusts; identify paths to Domain Admin |
| 7. Credential Access & Privilege Escalation | Kerberoasting, AS-REP roasting, local privesc |
| 8. Lateral Movement | Pivot across hosts using harvested credentials |
| 9. Domain Compromise | Achieve Domain Administrator access |
| 10. Detection & Defense Analysis | Blue-team detection opportunities per phase |

**Primary Tools Used:**
`nmap`, `gobuster`, `curl`, `netexec (nxc)`, `BloodHound`/`SharpHound`,
`Impacket suite`, `Hashcat`, `Rubeus`, `Mimikatz`, `PowerView`, `evil-winrm`
