# Index — Complete Topic Reference

A detailed index of every topic, technique, and command covered across all 13 reference files. Use this to quickly locate specific information.

---

## Table of Contents

- [1. Active Directory Testing](#1-active-directory-testing)
- [2. Ffuf Web Fuzzing Commands](#2-ffuf-web-fuzzing-commands)
- [3. Google Dorking Guide](#3-google-dorking-guide)
- [4. Hashcat Commands](#4-hashcat-commands)
- [5. Hash Identification Guide](#5-hash-identification-guide)
- [6. Linux Privilege Escalation Checklist](#6-linux-privilege-escalation-checklist)
- [7. Metasploit Framework Commands](#7-metasploit-framework-commands)
- [8. Common Ports Security Guide](#8-common-ports-security-guide)
- [9. Linux Server Hardening Guide](#9-linux-server-hardening-guide)
- [10. SQL Injection Login Bypass](#10-sql-injection-login-bypass)
- [11. SQLMap Commands](#11-sqlmap-commands)
- [12. Wireshark Display Filters](#12-wireshark-display-filters)
- [13. XSS Payloads](#13-xss-payloads)

---

## 1. Active Directory Testing

**File:** [ActiveDirectoryTesting.txt](ActiveDirectoryTesting.txt)  
**Lines:** 262 | **Category:** Internal Network Attacks

### Topics Covered

- **LLMNR/NBT-NS Poisoning**
  - Responder usage (`sudo responder -I eth0 -dwv`)
  - Capturing NTLMv1/NTLMv2 hashes from broadcast name resolution
  - Analyze mode and WPAD rogue proxy options
  - Hash cracking with Hashcat modes 5500/5600

- **AS-REP Roasting**
  - Impacket `GetNPUsers.py` — unauthenticated hash extraction
  - Targeting accounts with `DONT_REQUIRE_PREAUTH` flag
  - User enumeration via Kerbrute, OSINT, RID cycling
  - Hashcat mode 18200

- **Kerberoasting**
  - Impacket `GetUserSPNs.py` — TGS ticket extraction
  - Rubeus and PowerShell alternatives
  - Targeted Kerberoasting for specific SPNs
  - Hashcat mode 13100 (RC4) and 19600/19700 (AES)

- **Pass-the-Hash (PTH)**
  - `evil-winrm` with NTLM hash authentication
  - Impacket tools: `psexec.py`, `wmiexec.py`, `smbexec.py`
  - NetExec (CrackMapExec successor) for network spraying
  - NTLM hash format (LM:NT) and NetNTLM vs NTLM distinction

- **BloodHound Reconnaissance**
  - `bloodhound-python` data collection
  - BloodHound CE (Docker) and Legacy GUI workflows
  - SharpHound collectors (EXE and PowerShell)
  - Collection methods: All, DCOnly, Session, ACL
  - Key queries: shortest path to DA, DCSync rights, Kerberoastable users

- **DCSync (Domain Hash Dump)**
  - `secretsdump.py` for full domain hash extraction
  - Mimikatz `lsadump::dcsync` alternatives
  - Golden Ticket creation with `ticketer.py`
  - Required permissions: DS-Replication-Get-Changes

- **Attack Flow Summary**
  - Network Access → LLMNR → BloodHound → AS-REP → Kerberoasting → PTH → DCSync

---

## 2. Ffuf Web Fuzzing Commands

**File:** [FfufCommands.txt](FfufCommands.txt)  
**Lines:** 344 | **Category:** Web Reconnaissance

### Topics Covered

- **Basic Directory/File Fuzzing**
  - URL fuzzing with FUZZ keyword
  - File extension scanning (`-e .php,.html,.txt,.bak`)
  - Common wordlists: dirb, dirbuster, seclists

- **Subdomain/VHost Enumeration**
  - Host header fuzzing (`-H "Host: FUZZ.target.com"`)
  - Filter techniques for false positive removal (`-fs`, `-fw`)
  - HTTPS vhost fuzzing

- **POST Parameter Fuzzing**
  - Login brute forcing with POST data
  - JSON body fuzzing
  - Multiple FUZZ points with clusterbomb/pitchfork modes
  - Parameter name discovery

- **Header Fuzzing**
  - API key/token brute forcing
  - Authorization header fuzzing
  - Multiple header injection

- **Response Filtering Options**
  - Match filters: `-mc`, `-ml`, `-mw`, `-ms`, `-mr`
  - Exclusion filters: `-fc`, `-fl`, `-fw`, `-fs`, `-fr`

- **Performance Tuning**
  - Thread control (`-t`), rate limiting (`-rate`)
  - Request delays (`-p`), timeout settings

- **Recursive Scanning** — depth-limited automated deep enumeration
- **Output Options** — JSON, HTML, CSV, Markdown, all formats
- **Display Options** — colorized, verbose, silent modes
- **Advanced Techniques** — multiple FUZZ points, extension fuzzing, URL parameter fuzzing, cookie fuzzing
- **Workflow Summary** — Directory → Subdomains → Recursive → Parameters → Auth testing
- **Quick Reference** — all essential flags

---

## 3. Google Dorking Guide

**File:** [Google Dorks.txt](Google%20Dorks.txt)  
**Lines:** 540 | **Category:** OSINT / Reconnaissance

### Topics Covered

- **Core Operators**
  - `site:` — domain scoping
  - `inurl:` — URL pattern matching
  - `intitle:` — page title searching
  - `intext:` — body content searching
  - `ext:` / `filetype:` — file type discovery

- **Subdomain Discovery** — excluding www, targeting dev/staging/admin subdomains
- **File Type Discovery**
  - Documents: PDF, DOC, XLS, PPT, TXT
  - Configuration: XML, CONF, INI, ENV, YAML
  - Backups: BAK, OLD, SQL, ZIP, LOG
  - Source code: PHP, ASP, JS, Java, Python

- **URL Pattern Search** — admin panels, login pages, API endpoints, sensitive paths
- **Page Title Search** — open directories ("index of"), admin pages, error pages
- **Page Content Search** — SQL error messages, credential leaks, PHP errors

- **Third-Party Reconnaissance**
  - Pastebin & code sharing sites
  - GitHub/GitLab/Bitbucket code searches
  - Cloud storage: AWS S3, Azure Blob, Google Cloud

- **Log & Config File Hunting** — log files, .env files, backup files
- **Vulnerability Dorks** — WordPress, phpinfo, exposed databases (phpMyAdmin, Adminer, Jenkins, Grafana)

- **Operator Reference** — all search operators, boolean operators, OR scoping rules
- **Automation Tips** — GHDB, Pagodo, DorkSearch, rate limiting

---

## 4. Hashcat Commands

**File:** [HashcatCommands.txt](HashcatCommands.txt)  
**Lines:** 315 | **Category:** Password Cracking

### Topics Covered

- **Attack Modes** — Dictionary (`-a 0`), Combinator (`-a 1`), Mask (`-a 3`), Hybrid (`-a 6`/`-a 7`), Association (`-a 9`)
- **Common Hash Types** — MD5, SHA1/256/512, NTLM, md5crypt, sha512crypt, bcrypt, NetNTLMv1/v2, Kerberos TGS/AS-REP, WPA

- **Basic Commands**
  - Dictionary attack on MD5
  - Brute-force with mask attack (custom charsets: `?l`, `?u`, `?d`, `?s`, `?a`)
  - NTLM hash cracking (Windows)
  - Output to file and output format options

- **Rule-Based Attacks** — best64, rockyou-30000, d3ad0ne, stacking multiple rules
- **Utility Commands** — show cracked (`--show`), show remaining (`--left`), session management, status display, interactive keybindings
- **Optimized Kernels** (`-O`) — speed vs password length tradeoff
- **Force Start** (`--force`) — for testing environments

- **Advanced Workflows**
  - Complete password audit (4-step escalation)
  - Kerberoasting workflow (Impacket extraction → Hashcat cracking)
  - WiFi WPA2 cracking (hcxdumptool → hcxpcapngtool → Hashcat)
  - Linux shadow file cracking

- **Performance Tips** — workload profiles (`-w`), temperature monitoring, benchmarking (`-b`)

---

## 5. Hash Identification Guide

**File:** [HashIdentification.txt](HashIdentification.txt)  
**Lines:** 638 | **Category:** Password Cracking / Analysis

### Topics Covered

- **Identification Tools** — hashid, hash-identifier, haiti, name-that-hash
- **Simple Hash Types** — MD5, SHA-1, SHA-256, SHA-512 (length-based identification, Hashcat/John modes, where found)

- **Windows Hash Types**
  - NTLM — distinguishing from MD5, SAM/LSASS/NTDS.dit sources
  - NetNTLMv1 — format, Responder captures, mode 5500
  - NetNTLMv2 — format, capture workflow, mode 5600

- **Linux Hash Types**
  - MD5 Crypt (`$1$`) — mode 500
  - SHA-256 Crypt (`$5$`) — mode 7400
  - SHA-512 Crypt (`$6$`) — mode 1800
  - bcrypt (`$2a$/$2b$/$2y$`) — mode 3200, slow by design
  - yescrypt (`$y$`) — modern Linux default, not yet in Hashcat

- **Active Directory Hashes**
  - Kerberos TGS-REP — RC4 (13100), AES128 (19600), AES256 (19700)
  - Kerberos AS-REP — mode 18200

- **Application Hashes**
  - MySQL 4.1+ — asterisk prefix, mode 300
  - PostgreSQL MD5 — "md5" prefix, SCRAM-SHA-256 note
  - MSSQL 2005/2012+ — 0x0100/0x0200 prefix

- **Web/Token Hashes**
  - JWT — three-part base64 format, mode 16500, HMAC only
  - WordPress/phpBB (phpass) — `$P$`/`$H$` prefix, mode 400
  - Argon2 — `$argon2id$` prefix, not yet in Hashcat

- **Wireless Hashes** — WPA/WPA2 PMKID+EAPOL, mode 22000
- **Quick Identification Chart** — length-based and prefix-based lookup tables
- **Identification Workflow** — 5-step process from visual inspection to cracking

---

## 6. Linux Privilege Escalation Checklist

**File:** [LinuxPrivesecChecklist.txt](LinuxPrivesecChecklist.txt)  
**Lines:** 677 | **Category:** Post-Exploitation

### Topics Covered

- **Automated Enumeration Tools** — LinPEAS, LinEnum, Linux Smart Enumeration (LSE), pspy

- **Quick Win Checks**
  - Sudo privileges (`sudo -l`) — NOPASSWD, GTFOBins escapes (vim, find, python, less, awk, nmap)
  - SUID binaries — `find / -perm -4000`, exploitation examples (bash -p, find, cp, vim, python)
  - SGID binaries — shadow/disk/admin group execution

- **Scheduled Tasks**
  - Cron jobs — writable scripts, PATH hijacking, wildcard injection
  - Systemd timers & services — writable service files

- **System Enumeration**
  - Kernel exploits — Dirty COW, Baron Samedit, PwnKit, Dirty Pipe, Dirty Cred, GameOver(lay), Looney Tunables, nf_tables (CVE-2024-1086)
  - Running processes — root services, version detection

- **File & Permission Checks**
  - Writable sensitive files — `/etc/passwd` exploitation, readable `/etc/shadow`
  - Credential hunting — bash history, config files, SSH keys, AWS credentials, database configs
  - Capabilities — `cap_setuid`, `cap_dac_override`, `cap_sys_admin` exploitation

- **Group Memberships** — docker (instant root), lxd/lxc, disk, adm, video, sudo groups
- **Network-Based Privesc** — NFS `no_root_squash`, internal services, port forwarding (SSH, chisel)
- **Environment Checks** — PATH hijacking, LD_PRELOAD/LD_LIBRARY_PATH injection
- **Container Escapes** — Docker detection, privileged container mount, Docker socket, CAP_SYS_ADMIN
- **Priority Order** — ranked checklist from sudo to container escape
- **One-Liner Enumeration** — single command covering all quick checks

---

## 7. Metasploit Framework Commands

**File:** [MetasploitCommands.txt](MetasploitCommands.txt)  
**Lines:** 748 | **Category:** Exploitation Framework

### Topics Covered

- **Starting Metasploit** — `msfconsole`, quiet mode, database initialization
- **Basic Navigation** — searching modules (type/platform/CVE/rank filters), selecting modules, module info

- **Module Configuration**
  - Setting options (local/global): RHOSTS, RPORT, LHOST, LPORT, credentials
  - Multiple targets: IP ranges, CIDR, file input
  - Payload selection — Meterpreter (Windows/Linux/PHP/Java), staged vs stageless

- **Execution** — `run`/`exploit`, background jobs (`-j`), vulnerability checking (`check`)
- **Job Management** — listing, killing jobs

- **Session Management** — listing, interacting, backgrounding, upgrading shell to Meterpreter, killing sessions

- **Meterpreter Commands**
  - System info: `sysinfo`, `getuid`, `getpid`, `ps`, `getprivs`
  - File system: navigation, file operations, search, upload/download
  - Networking: `ipconfig`, `route`, `arp`, `netstat`, port forwarding
  - Process management: `ps`, `migrate`, `execute`, `shell`

- **Privilege Escalation**
  - `getsystem` techniques (named pipe impersonation, token duplication, EfsPotato)
  - Local exploit suggester fallback

- **Credential Harvesting**
  - `hashdump` — SAM hashes
  - Kiwi (mimikatz): `creds_all`, `creds_msv`, `creds_wdigest`, `creds_kerberos`, `lsa_dump_sam`
  - Keylogging: `keyscan_start`, `keyscan_dump`, `keyscan_stop`

- **Persistence** — post modules (registry, startup folder, service persistence)
- **Pivoting** — `autoroute`, SOCKS proxy setup, proxychains integration

- **Auxiliary Modules**
  - Scanning: port scan, SMB version/shares/EternalBlue, SSH/HTTP/FTP version
  - Brute forcing: SSH, SMB, FTP login modules

- **Post-Exploitation Modules** — Windows/Linux enumeration, credential gathering, local exploit suggester
- **Database Integration** — importing Nmap/Nessus scans, hosts/services/vulns/creds queries

- **Payload Generation (msfvenom)**
  - Windows/Linux executables, web payloads (PHP/ASP/JSP/WAR), scripting payloads (Python/PowerShell)
  - Encoder warning (shikata_ga_nai ineffective against modern AV)

- **Handler Setup** — `multi/handler` for catching reverse connections

- **Common Workflows**
  - EternalBlue (MS17-010)
  - Web app to shell
  - Pivoting to internal network
  - Credential harvesting

---

## 8. Common Ports Security Guide

**File:** [Ports.txt](Ports.txt)  
**Lines:** 937 | **Category:** Network Security

### Ports Covered

| Port | Service | Section |
|------|---------|---------|
| 21 | FTP | File Transfer Services |
| 22 | SSH | File Transfer Services |
| 23 | Telnet | File Transfer Services |
| 25 | SMTP | Email Services |
| 53 | DNS | DNS Services |
| 80 | HTTP | Web Services |
| 88 | Kerberos | Kerberos & AD Services |
| 110 | POP3 | Email Services |
| 123 | NTP | Network Services |
| 135 | MS-RPC | Windows Services |
| 139 | NetBIOS | Windows Services |
| 143 | IMAP | Email Services |
| 161/162 | SNMP | Network Services |
| 389 | LDAP | Directory Services |
| 443 | HTTPS | Web Services |
| 445 | SMB | Windows Services |
| 514 | Syslog | Network Services |
| 636 | LDAPS | Directory Services |
| 993 | IMAPS | Email Services |
| 995 | POP3S | Email Services |
| 1433 | MSSQL | Database Services |
| 3306 | MySQL | Database Services |
| 3389 | RDP | Windows Services |
| 5432 | PostgreSQL | Database Services |
| 8080 | HTTP-Alt | Web Services |

Each port includes: description, common vulnerabilities, testing workflow (Nmap scripts, Hydra/Medusa brute force, Metasploit modules), and protection recommendations.

- **Quick Reference Table** — all ports with secure alternatives, priority, and common attacks
- **Scanning Workflow** — port discovery → service detection → vulnerability scanning → manual testing

---

## 9. Linux Server Hardening Guide

**File:** [SecureHardening.txt](SecureHardening.txt)  
**Lines:** 1150 | **Category:** Defensive Security

### Phases Covered

- **Compatibility Matrix** — supported distros (Debian/Ubuntu, RHEL/Rocky/Alma/CentOS/Fedora), EOL warnings
- **Hardening Philosophy** — Zero Trust, Defense in Depth, Least Privilege

- **Phase 1: Initial System Setup** — system updates, hostname/timezone, admin user creation
- **Phase 2: SSH Hardening (Critical)**
  - ED25519 key generation and deployment
  - Full `sshd_config` hardening (port change, root disable, password disable, key exchange algorithms, ciphers, MACs)
  - Key permissions reference

- **Phase 3: Firewall Configuration**
  - UFW (Debian/Ubuntu) — with rate limiting
  - firewalld (RHEL/CentOS)
  - iptables — manual rules with connection tracking
  - nftables — modern replacement

- **Phase 4: Fail2Ban** — installation, jail configuration, aggressive SSH protection, ban/unban management
- **Phase 5: User Account Security** — password policies (pwquality, NIST vs CIS), root lockdown, sudo hardening, unused account removal
- **Phase 6: File System Security** — permissions for sensitive files, SUID/SGID audit, mount options (noexec/nosuid/nodev), shared memory hardening
- **Phase 7: Kernel Hardening** — sysctl network security (SYN flood, ICMP, spoofing), memory protection (ASLR, ptrace, kptr_restrict), kernel module blacklisting
- **Phase 8: Service Hardening** — disabling unnecessary services, securing cron and at daemon
- **Phase 9: Logging & Monitoring** — rsyslog, auditd rules (identity, SSH, sudo, logins, modules, mounts, deletions), logwatch
- **Phase 10: Automatic Updates** — unattended-upgrades (Debian/Ubuntu), dnf-automatic (RHEL/CentOS)
- **Phase 11: Additional Security** — rkhunter, chkrootkit, lynis, GRUB password, Ctrl+Alt+Del masking, legal banners
- **Verification Checklist** — 10-point verification commands
- **Emergency Commands** — lockdown, failed logins, rootkit checks, full audit

---

## 10. SQL Injection Login Bypass

**File:** [SQLiLogInBypass.txt](SQLiLogInBypass.txt)  
**Lines:** 532 | **Category:** Web Exploitation

### Topics Covered

- **How It Works** — typical login query manipulation, OR 1=1 logic, comment-out technique

- **Universal Payloads**
  - Classic OR-based bypass (`' OR 1=1 --`)
  - String comparison bypass (`' OR '1'='1`)
  - Empty string logic (`' OR ''='`)
  - Double quote variants

- **User Spoofing Payloads** — login as admin, admin with comment, first user in database

- **Database-Specific Payloads**
  - MySQL/MariaDB — `#` comments, special syntax
  - Microsoft SQL Server — `--` comments, OFFSET/FETCH, WAITFOR DELAY
  - PostgreSQL — space-after-dash requirement, `pg_sleep`
  - Oracle — `ROWNUM` limits
  - SQLite — `sqlite_version()`

- **Parenthesis Payloads** — single, double, mixed/unknown structure
- **Filter Bypass Payloads** — case variation, whitespace alternatives (tab, newline), keyword alternatives (LIKE, IN, BETWEEN, REGEXP), URL encoding, double encoding, Unicode/UTF-8
- **Boolean-Based Payloads** — TRUE/FALSE keywords, MySQL integer-as-boolean
- **Integer Injection** — unquoted and quoted integer contexts
- **Limit/Offset Payloads** — per-database row limiting syntax
- **Null Byte Injection** — `%00` termination

- **Testing Workflow** — 6-step process: identify inputs → test vulnerability → determine DBMS → try payloads → find column count → extract data
- **Quick Copy-Paste List** — universal, with limit, filter bypass, user spoofing, parenthesis payloads

---

## 11. SQLMap Commands

**File:** [SQLMapCommands.txt](SQLMapCommands.txt)  
**Lines:** 664 | **Category:** Web Exploitation / Automation

### Topics Covered

- **Phase 1: Target Testing**
  - URL testing (`-u`), POST data (`--data`), request file from Burp (`-r`)
  - Parameter specification and skipping
  - Proxy routing (Burp, Tor)

- **Phase 2: Detection Options**
  - Level (1–5) and Risk (1–3) settings
  - Injection techniques (BEUSTQ)
  - Database fingerprinting (`--dbms`)

- **Phase 3: Enumeration**
  - Database/table/column enumeration
  - Data extraction with `--dump`, column selection, row limits
  - Search functionality (`--search -D/-T/-C`)

- **Phase 4: User Enumeration** — current user, all users, DBA check, privileges, roles, password hash extraction

- **Phase 5: Advanced Exploitation**
  - File system access (`--file-read`, `--file-write`)
  - OS command execution (`--os-shell`, `--os-cmd`)
  - SQL shell (`--sql-shell`, `--sql-query`)
  - Out-of-band access (`--os-pwn`, `--os-smbrelay`)

- **Evasion Techniques**
  - User-Agent manipulation (random, custom, mobile)
  - Tamper scripts (space2comment, randomcase, base64encode, charencode, database-specific)
  - Timing/throttling (delay, randomize, safe-freq)
  - WAF/IPS bypass

- **Authentication** — cookie-based, HTTP Basic/NTLM, header injection testing
- **Performance Options** — threading (max 10), optimization flags, batch mode
- **Complete Workflows** — full database extraction, login form testing, WAF bypass, privilege escalation, authenticated testing, blind injection
- **Output Options** — sessions, config files, verbosity levels (0–6)

---

## 12. Wireshark Display Filters

**File:** [WiresharkFilters.txt](WiresharkFilters.txt)  
**Lines:** 985 | **Category:** Network Analysis

### Topics Covered

- **Filter Syntax Basics** — comparison operators, logical operators, grouping
- **Basic Protocol Filters** — HTTP, DNS, TLS, FTP, SMTP, POP, IMAP, SSH, SMB, DHCP, ARP, ICMP
- **IP/Port/MAC Filters** — source/destination, subnet, ranges, exclusions
- **TCP Flags** — SYN, SYN-ACK, RST, FIN, PUSH
- **Stream Following** — TCP/UDP/HTTP stream isolation
- **Noise Reduction** — hiding ARP/DNS/ICMP, broadcast/multicast

- **Workflow 1: Password Hunting**
  - FTP/Telnet/HTTP/POP3/IMAP/SMTP credentials
  - Password string search in TCP payloads
  - HTTP POST data analysis
  - NTLM/Windows authentication (hash extraction for Hashcat mode 5600)
  - Kerberos authentication (AS-REQ/REP, TGS-REQ/REP, ticket extraction)
  - Database credentials (MySQL, PostgreSQL, MSSQL)
  - Complete hunting workflow (6 steps)

- **Workflow 2: Attacker Detection**
  - Port scanning: SYN, NULL, FIN, XMAS, UDP scan detection
  - Brute force: SSH, FTP, HTTP login, SMB failure detection
  - ARP spoofing: gratuitous ARP, duplicate IP detection
  - DNS attacks: zone transfer, amplification, tunneling (long subdomain names)
  - Malware/C2 communication: beaconing, unusual User-Agents, non-standard ports, IRC
  - Lateral movement: SMB admin shares, PSExec, WMI, WinRM, RDP
  - Data exfiltration: large transfers, ICMP tunneling, DNS exfiltration
  - Complete detection workflow (7 steps)

- **Workflow 3: Sensitive Data Extraction**
  - Credit card patterns, email addresses, SSN patterns
  - API keys/tokens, AWS keys, JWT tokens
  - Private keys and certificates
  - Configuration and database connection strings
  - Complete extraction workflow (6 steps)

- **Workflow 4: Cleartext & Image Extraction**
  - All cleartext protocol identification
  - HTTP object export (images, PDFs, documents, archives, executables)
  - SMB/CIFS file extraction
  - FTP file reassembly
  - Email attachment extraction (MIME/base64)
  - DNS tunneling data extraction
  - Manual image carving (JPEG/PNG/GIF/PDF/ZIP headers)
  - Bulk extraction tools: tshark, NetworkMiner, foremost, binwalk

- **Analysis Statistics** — Protocol Hierarchy, Conversations, Endpoints, IO Graph, DNS, HTTP, Flow Graph

---

## 13. XSS Payloads

**File:** [XssPayloads.txt](XssPayloads.txt)  
**Lines:** 985 | **Category:** Web Exploitation

### Topics Covered

- **Section 1: Basic Payloads**
  - Standard PoC: `<script>alert(1)</script>` and modern alternatives
  - Image tag vectors (onerror/onload)
  - SVG vectors (onload, animate, set)
  - Body/document vectors
  - Input/form vectors (autofocus for instant execution)
  - Media tag vectors (audio/video)
  - Iframe vectors (javascript: protocol, srcdoc)
  - HTML5 elements: details/summary (ontoggle), marquee

- **Section 2: Context Breakouts**
  - HTML tag breakout (`"><script>`, `</textarea>`, `</title>`)
  - Attribute breakout (double quote, single quote, no quote contexts)
  - JavaScript string breakout (template literals, `</script>` injection)
  - Comment breakout (HTML and JavaScript comments)
  - href/src attribute injection (javascript:, data: protocols)

- **Section 3: Filter Bypasses**
  - Case variation
  - Encoding: URL, double URL, HTML entity (decimal/hex), Unicode
  - Base64 encoding with `eval(atob())`
  - Whitespace bypasses (tab, newline, carriage return, forward slash)
  - Tag manipulation (nested, malformed, extra attributes, unclosed)
  - Keyword bypasses: script, alert, onerror, parentheses, quotes
  - Comment insertion (JavaScript comments work, HTML comments legacy)
  - Protocol bypasses (HTML entity encoded `javascript:`)

- **Section 4: DOM-Based XSS**
  - Sources: `document.URL`, `location.hash`, `window.name`, `document.referrer`
  - Sinks: `eval()`, `document.write()`, `innerHTML`, jQuery `$().html()`
  - DOM XSS payloads (hash-based, URL parameter, innerHTML)
  - Testing methodology

- **Section 5: Stored XSS** — injection points (profiles, comments, messages, filenames), persistence testing
- **Section 6: Reflected XSS** — injection points (URL parameters, error messages), testing methodology

- **Section 7: Advanced Techniques**
  - Polyglot payloads (multi-context)
  - SVG file XSS
  - PDF XSS
  - Mutation XSS (mXSS) / DOMPurify bypass
  - Template injection: AngularJS (1.6+ and <1.6), Vue.js v2, SSTI distinction
  - Blind XSS — XSS Hunter Express, contact forms, headers

- **Section 8: Event Handlers** — complete list: mouse, keyboard, focus, form, clipboard, load, media, drag, touch, animation, transition events

- **Section 9: Testing Workflow**
  - 6-step methodology: identify inputs → test reflection → determine context → identify filters → craft bypass → verify execution
  - Character testing
  - Quick filter detection
  - Automated tools: Burp Intruder, ZAP, XSStrike, Dalfox

- **Section 10: Exploitation**
  - Cookie stealing (with HttpOnly caveat)
  - Keylogging
  - Session hijacking
  - Phishing via XSS
  - Defacement
  - Worm propagation (Samy worm concept)

---

## Cross-Reference Quick Lookup

### By Attack Type

| Attack | Primary File | Supporting Files |
|--------|-------------|-----------------|
| SQL Injection | SQLi Login Bypass, SQLMap | Google Dorks (error dorks) |
| XSS | XSS Payloads | Ffuf (parameter discovery) |
| Password Cracking | Hashcat Commands | Hash Identification, AD Testing |
| Active Directory | AD Testing | Hash Identification, Hashcat |
| Network Scanning | Ports Guide | Metasploit, Wireshark |
| Web Fuzzing | Ffuf Commands | Google Dorks |
| Privilege Escalation | Linux Privesc | Metasploit (post modules) |
| Traffic Analysis | Wireshark Filters | Ports Guide |
| Server Defense | Secure Hardening | Ports Guide (protection sections) |

### By Tool

| Tool | Primary File | Sections |
|------|-------------|----------|
| Hashcat | Hashcat Commands, Hash Identification | Attack modes, hash types, workflows |
| Metasploit | Metasploit Commands | All 24 sections |
| SQLMap | SQLMap Commands | 8 phases + 6 workflows |
| Ffuf | Ffuf Commands | 10 techniques |
| Wireshark | Wireshark Filters | 4 workflows |
| Nmap | Ports Guide | Every port's testing workflow |
| Responder | AD Testing | LLMNR poisoning |
| BloodHound | AD Testing | Reconnaissance section |
| Impacket | AD Testing, Hash ID | secretsdump, GetUserSPNs, GetNPUsers |
| Hydra | Ports Guide | FTP, SSH, RDP, MySQL brute force |
| LinPEAS | Linux Privesc | Automated enumeration |
| Fail2Ban | Secure Hardening | Phase 4 |
| Burp Suite | SQLMap, SQLi, XSS | Request capture, testing |

---

## Legal Notice

All materials are for **authorized penetration testing and educational purposes only**. See [LEGAL_DISCLAIMER.md](LEGAL_DISCLAIMER.md).
