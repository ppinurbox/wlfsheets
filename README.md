# Cybersecurity Reference & Cheat Sheet Collection

A curated, high-quality distillation of cybersecurity knowledge — condensed from the vast amount of information available into a focused set of tested workflows and up-to-date references. Unlike repositories containing hundreds of sheets, this collection prioritizes quality over quantity, providing only the most essential and actionable material.

A comprehensive library of **13 penetration testing and security reference guides** covering offensive security tools, techniques, and defensive hardening strategies. Designed as a quick-reference knowledge base for cybersecurity professionals, ethical hackers, and students preparing for certifications or engagements.

> **Important:** All materials in this repository are intended for **authorized security testing and educational purposes only**. See [LEGAL_DISCLAIMER.md](LEGAL_DISCLAIMER.md) for full terms.

---

## Repository Overview

| # | File | Category | Description |
|---|------|----------|-------------|
| 1 | [ActiveDirectoryTesting.txt](ActiveDirectoryTesting.txt) | Internal Network | Active Directory attack chain — LLMNR poisoning, AS-REP Roasting, Kerberoasting, Pass-the-Hash, BloodHound recon, and DCSync |
| 2 | [FfufCommands.txt](FfufCommands.txt) | Web Recon | Ffuf web fuzzer — directory/file discovery, vhost enumeration, POST parameter fuzzing, header fuzzing, filtering, and recursive scanning |
| 3 | [Google Dorks.txt](Google%20Dorks.txt) | OSINT / Recon | Google Dorking — advanced search operators for subdomain discovery, sensitive file hunting, credential leaks, cloud storage exposure, and vulnerability identification |
| 4 | [HashcatCommands.txt](HashcatCommands.txt) | Password Cracking | Hashcat — dictionary, brute-force, mask, rule-based, and hybrid attacks with session management and workflow examples |
| 5 | [HashIdentification.txt](HashIdentification.txt) | Password Cracking | Hash identification — visual identification guide for MD5, SHA, NTLM, NetNTLM, bcrypt, Kerberos, JWT, WordPress, WPA, yescrypt, Argon2, and database hashes with Hashcat/John modes |
| 6 | [LinuxPrivesecChecklist.txt](LinuxPrivesecChecklist.txt) | Post-Exploitation | Linux privilege escalation — sudo, SUID/SGID, cron jobs, kernel exploits, capabilities, group abuse (docker/lxd), NFS, container escapes, and credential hunting |
| 7 | [MetasploitCommands.txt](MetasploitCommands.txt) | Exploitation Framework | Metasploit Framework — module navigation, payload selection, Meterpreter commands, pivoting, credential harvesting, persistence, msfvenom payload generation, and post-exploitation |
| 8 | [Ports.txt](Ports.txt) | Network Security | Common ports security guide — 24 services with vulnerability descriptions, testing workflows (Nmap/Hydra/Metasploit), and protection recommendations |
| 9 | [SecureHardening.txt](SecureHardening.txt) | Defensive Security | Linux server hardening — 11-phase guide covering SSH hardening, firewalls (UFW/firewalld/iptables/nftables), Fail2Ban, kernel hardening, audit rules, automatic updates, and CIS benchmark alignment |
| 10 | [SQLiLogInBypass.txt](SQLiLogInBypass.txt) | Web Exploitation | SQL injection login bypass — universal payloads, database-specific variants (MySQL, MSSQL, PostgreSQL, Oracle, SQLite), filter bypass techniques, and testing workflow |
| 11 | [SQLMapCommands.txt](SQLMapCommands.txt) | Web Exploitation | SQLMap — automated SQL injection testing, enumeration, data extraction, OS shell access, tamper scripts, WAF bypass, and evasion techniques |
| 12 | [WiresharkFilters.txt](WiresharkFilters.txt) | Network Analysis | Wireshark display filters — password hunting, attacker detection (scan/brute force/ARP spoof/DNS tunnel/C2), sensitive data extraction, cleartext protocol analysis, and file carving |
| 13 | [XssPayloads.txt](XssPayloads.txt) | Web Exploitation | XSS payloads — basic vectors, context breakouts, filter bypasses (encoding, case, whitespace, keyword), DOM/Stored/Reflected XSS, advanced techniques (polyglots, blind XSS, mXSS), and exploitation (cookie theft, keylogging) |

---

## Category Breakdown

### Reconnaissance & OSINT
- **Google Dorks** — Passive reconnaissance via search engine operators
- **Ffuf Commands** — Active web application discovery and fuzzing
- **Ports Guide** — Service identification and attack surface mapping

### Network & Active Directory
- **Active Directory Testing** — Complete AD attack chain from initial access to domain compromise
- **Wireshark Filters** — Network traffic analysis, credential extraction, and attack detection

### Web Application Security
- **SQL Injection Login Bypass** — Manual SQLi payloads for authentication bypass
- **SQLMap Commands** — Automated SQL injection exploitation
- **XSS Payloads** — Cross-site scripting vectors, bypasses, and exploitation

### Password Cracking & Hash Analysis
- **Hash Identification** — Identify unknown hash types by format, length, and prefix
- **Hashcat Commands** — GPU-accelerated password cracking workflows

### Post-Exploitation
- **Metasploit Commands** — Exploitation framework covering the full kill chain
- **Linux Privilege Escalation** — Comprehensive privesc checklist with exploitation examples

### Defensive Security
- **Secure Hardening** — 11-phase Linux server hardening guide (SSH, firewall, kernel, logging, updates)

---

## Typical Engagement Workflow

```
1. Reconnaissance
   ├── Google Dorks (passive)
   ├── Ffuf / Port Scanning (active)
   └── Wireshark (network analysis)

2. Exploitation
   ├── SQLi / XSS (web apps)
   ├── Metasploit (services)
   └── AD Attacks (internal network)

3. Post-Exploitation
   ├── Linux Privesc Checklist
   ├── Credential Harvesting
   └── Hash Cracking (Hashcat)

4. Remediation
   └── Secure Hardening Guide
```

---

## Tools Referenced

| Tool | Purpose | Files Referenced In |
|------|---------|---------------------|
| Nmap | Port scanning & service detection | Ports, AD Testing |
| Hashcat | Password/hash cracking | Hashcat Commands, Hash ID, AD Testing |
| Metasploit / msfvenom | Exploitation framework | Metasploit Commands, Ports |
| SQLMap | Automated SQL injection | SQLMap Commands |
| Ffuf | Web fuzzing | Ffuf Commands |
| Wireshark / tshark | Packet analysis | Wireshark Filters |
| Responder | LLMNR/NBT-NS poisoning | AD Testing |
| BloodHound | AD attack path mapping | AD Testing |
| Impacket (secretsdump, GetUserSPNs, etc.) | AD exploitation toolkit | AD Testing, Hash ID |
| Hydra / Medusa | Brute-force attacks | Ports |
| Burp Suite | Web proxy & testing | SQLi, XSS, Ffuf |
| LinPEAS / LinEnum | Linux enumeration | Linux Privesc |
| Fail2Ban | Brute-force protection | Secure Hardening |
| Lynis / rkhunter | Security auditing | Secure Hardening |

---

## Quick Start

1. **Identify your phase** — Recon, exploitation, post-exploitation, or hardening
2. **Open the relevant file** — See the [Index](index.md) for a detailed topic breakdown
3. **Follow the workflow sections** — Each file includes step-by-step workflows and real command examples
4. **Cross-reference** — Hash types in AD Testing link to Hash Identification; cracking commands link to Hashcat

---

## File Format

All reference guides follow a consistent structure:
- **Numbered sections** with clear headers
- **Command syntax** with copy-paste ready examples
- **"When to Use"** context explaining real-world scenarios
- **Workflow examples** with step-by-step attack/defense chains
- **Quick reference tables** for fast lookup during engagements

---

## Legal & Ethical Use

This collection is provided strictly for **authorized penetration testing, security research, and educational purposes**. Unauthorized access to computer systems is illegal. Always obtain proper written authorization before testing. See [LEGAL_DISCLAIMER.md](LEGAL_DISCLAIMER.md) for the full legal disclaimer.
