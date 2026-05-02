# 🔐 Zero to Job-Ready Security Engineer: 2026 Roadmap

![Role](https://img.shields.io/badge/Role-Security_Engineer-red?style=for-the-badge&logo=hackthebox)
![Track](https://img.shields.io/badge/Track-AppSec_%2B_Purple_Team-purple?style=for-the-badge)
![Frameworks](https://img.shields.io/badge/Frameworks-OWASP_%7C_MITRE_ATT%26CK_%7C_NIST-blue?style=for-the-badge)
![Timeline](https://img.shields.io/badge/Timeline-12--18_Months-orange?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)
![Philosophy](https://img.shields.io/badge/Philosophy-Learning_In_Public-blueviolet?style=for-the-badge)

> *"Theory without labs is worthless. Every concept gets practiced."*

A structured, technical roadmap from zero to job-ready as a **Security Engineer** — covering Offensive Security, Defensive Engineering, and Purple Teaming. Built on OWASP, MITRE ATT&CK v14, NIST SP 800-53 Rev 5, and SANS Institute curriculum.

**Target Roles:** Application Security Engineer | Penetration Tester | Detection Engineer | Purple Team Analyst | Security Operations Engineer

---

## 📖 Table of Contents

- [Ground Rules](#ground-rules)
- [Phase 1: Foundations](#phase-1-foundations-the-non-negotiables)
  - [1.1 Networking Fundamentals](#11-networking-fundamentals)
  - [1.2 Linux Mastery](#12-linux-mastery)
  - [1.3 Windows Internals](#13-windows-internals)
  - [1.4 Programming for Security](#14-programming-for-security)
- [Phase 2: Offensive Security](#phase-2-offensive-security)
  - [2.1 Reconnaissance](#21-reconnaissance)
  - [2.2 Network Attacks](#22-network-attacks)
  - [2.3 Web Application Security](#23-web-application-security-appsec-core)
  - [2.4 System Exploitation](#24-system-exploitation)
  - [2.5 Active Directory Attacks](#25-active-directory-attacks)
- [Phase 3: Defensive Engineering](#phase-3-defensive-engineering)
  - [3.1 SIEM and Detection Engineering](#31-security-operations-and-siem)
  - [3.2 Threat Hunting](#32-threat-hunting)
  - [3.3 DFIR](#33-digital-forensics-and-incident-response-dfir)
  - [3.4 Security Architecture](#34-security-architecture-and-hardening)
- [Phase 4: Purple Teaming](#phase-4-purple-teaming-and-advanced-specializations)
  - [4.1 Purple Team Operations](#41-purple-team-operations)
  - [4.2 Cloud Security](#42-cloud-security)
  - [4.3 Secure Code Review](#43-secure-code-review)
  - [4.4 API Security](#44-api-security)
- [Phase 5: Certs, Portfolio, and Jobs](#phase-5-certifications-portfolio-and-job-preparation)
- [Phase 6: Continuous Development](#phase-6-continuous-development)
- [Vulnerable Lab Environments](#vulnerable-lab-environments)
- [90-Day Quick-Start Schedule](#90-day-quick-start-schedule)
- [Additional Resources](#additional-resources)
- [Author](#author)

---

## ⚡ Ground Rules

> [!IMPORTANT]
> These are non-negotiable prerequisites before starting. Skip them and you will struggle.

| Rule | Detail |
|---|---|
| **Labs over theory** | Every concept must be practiced. Reading is not enough. |
| **Dedicated lab machine** | Minimum 16GB RAM, 500GB SSD. VMware Workstation Pro or VirtualBox. |
| **Security journal** | Document every exploit, bypass, and detection mechanism you discover. |
| **GitHub reflects your work** | Employers look at commits, not certificates alone. |

---

## 🏗️ Phase 1: Foundations — The Non-Negotiables

**Duration:** 6 to 8 Weeks

**Goal:** Build the technical bedrock that every security concept will rest on. No shortcuts.

---

### 1.1 Networking Fundamentals

**Concept:** TCP/IP Stack, Protocols, and Packet Analysis

**Technical Depth:**
- OSI model (all 7 layers) — understand what breaks at each layer during an attack
- TCP 3-way handshake, connection states, RST/FIN attacks
- IP addressing, subnetting (CIDR), routing tables, NAT
- DNS: full resolution chain, zone transfers, DNS over HTTPS
- HTTP/1.1, HTTP/2, HTTP/3 — headers, methods, status codes, keep-alive
- TLS 1.2 vs TLS 1.3 — cipher suites, certificate chains, handshake process
- ARP, ICMP, DHCP — how these are abused (ARP spoofing, ICMP tunneling)
- Protocols: FTP, SMTP, SSH, RDP, SMB and their weaknesses by design

> [!NOTE]
> **The Security Why:** Every network attack — from MITM to lateral movement — operates on these protocols. Defenders who do not understand packet-level behavior cannot write detection rules. Attackers who do can exfiltrate through DNS or tunnel C2 over HTTPS undetected.

**Labs and Resources:**

| Resource | Focus |
|---|---|
| Wireshark | Capture and analyze real traffic on your home network |
| TryHackMe: "Pre-Security" + "Network Fundamentals" | Guided path |
| OverTheWire: Bandit | Networking concepts embedded in wargame |
| Book: Computer Networks by Tanenbaum (Ch. 1-5) | Deep theory |
| pfSense as virtual firewall | Route and inspect traffic hands-on |

---

### 1.2 Linux Mastery

**Concept:** Linux OS Internals and Command-Line Proficiency

**Technical Depth:**
- Filesystem hierarchy: `/proc`, `/sys`, `/etc`, `/var/log` — what lives where and why
- File permissions: `rwx`, SUID/SGID bits, sticky bit, ACLs
- Process management: `ps`, `top`, `htop`, `/proc/[PID]/`, inter-process communication
- User/group management, `sudo` mechanics, PAM (Pluggable Authentication Modules)
- Bash scripting: loops, conditionals, functions, regex with `grep`/`sed`/`awk`
- `cron`, `systemd` services, init systems — persistence mechanisms live here
- Network tools: `netstat`, `ss`, `ip`, `iptables`, `nftables`, `tcpdump`
- Log files: `/var/log/auth.log`, `/var/log/syslog`, `journalctl`

> [!NOTE]
> **The Security Why:** Linux runs ~96% of the internet's servers. Post-exploitation means reading `/etc/shadow`, abusing SUID binaries, and living-off-the-land with native tools. MITRE ATT&CK T1548 (Abuse Elevation Control) is a Linux-native technique.

**Labs and Resources:**

| Resource | Focus |
|---|---|
| OverTheWire: Bandit (all 34 levels) then Narnia | Linux fundamentals via wargame |
| TryHackMe: "Linux Fundamentals" (all 3 parts) | Guided learning |
| TryHackMe: "Linux Privilege Escalation" | Offensive Linux |
| Kali Linux or Parrot OS as primary lab VM | Attack platform |
| `linpeas.sh` | Study every check it performs and understand why |

---

### 1.3 Windows Internals

**Concept:** Windows OS Architecture and Active Directory Fundamentals

**Technical Depth:**
- Windows architecture: kernel mode vs user mode, WIN32 API, NTDLL
- Registry: hive structure, run keys, common malware persistence locations
- NTFS: alternate data streams, file permissions, inheritance
- Windows authentication: NTLM, Kerberos (TGT, TGS, PAC), SAM database
- Active Directory: forests, domains, trusts, OUs, GPOs, LDAP structure
- Critical Event IDs: `4624` (logon), `4625` (failed logon), `4688` (process creation), `4776` (NTLM auth)
- PowerShell: execution policies, constrained language mode, AMSI
- Windows Defender internals: how it detects, what it misses

> [!NOTE]
> **The Security Why:** 90%+ of enterprise environments run Windows with Active Directory. Credential dumping (MITRE T1003), Pass-the-Hash, Kerberoasting, DCSync — all exploit Windows-specific authentication mechanisms.

**Labs and Resources:**

| Resource | Focus |
|---|---|
| TryHackMe: "Windows Fundamentals" (all 3) + "Active Directory Basics" | Core Windows knowledge |
| Windows Server 2019 + Windows 10 VM in a domain | Hands-on AD lab |
| Sysinternals Suite (Process Monitor, Autoruns) | Deep OS visibility |
| HackTheBox: "Active" and "Forest" | AD-focused beginner machines |

---

### 1.4 Programming for Security

**Concept:** Python, Bash, and PowerShell for Security Automation

**Technical Depth:**
- Python: sockets, `subprocess`, `os`/`sys`, `requests`, `scapy` for packet crafting, JSON/XML parsing, writing exploits
- Bash: recon automation scripts, log parsing, chaining tools with pipes
- PowerShell: cmdlets, WinRM remoting, .NET access, AMSI bypass techniques, red team one-liners
- Basic C/C++: memory layout (stack, heap, BSS), pointers — essential for exploit development later
- Reading and understanding existing exploit code (Python, Ruby Metasploit modules)

> [!WARNING]
> **The Security Why:** A security engineer who cannot script is a liability. MITRE T1059 (Command and Scripting Interpreter) is one of the most-used ATT&CK techniques. Custom exploits, detection rules, and bypass tools all require code.

**Labs and Resources:**

| Resource | Focus |
|---|---|
| Write a Python port scanner from scratch (no nmap) | Core skill builder |
| Write a Python subdomain bruteforcer | Automation practice |
| Book: Black Hat Python by Justin Seitz | Work through every chapter |
| HackTheBox challenges requiring custom scripts | Applied scripting |

---

## ⚔️ Phase 2: Offensive Security

**Duration:** 10 to 14 Weeks

**Goal:** Understand every major attack class at a technical depth sufficient to both exploit AND detect it.

---

### 2.1 Reconnaissance

**Concept:** OSINT and Active Reconnaissance Techniques

**Technical Depth:**
- Passive OSINT: WHOIS, certificate transparency logs (`crt.sh`), Shodan, Censys, LinkedIn, GitHub dorking
- Google dorks: `site:`, `filetype:`, `inurl:`, `intitle:` — building complex dork chains
- DNS enumeration: zone transfers, subdomain brute-forcing, record analysis (A, MX, TXT, CNAME, SRV)
- Active recon: Nmap (SYN, UDP, version, script scans), service fingerprinting
- Web tech fingerprinting: Wappalyzer, WhatWeb, HTTP headers, cookie analysis
- Cloud recon: S3 bucket enumeration, Azure/GCP exposed endpoints
- GitHub/GitLab recon: leaked API keys, `.env` files, commit history with sensitive data

> [!IMPORTANT]
> **The Security Why:** MITRE ATT&CK TA0043 (Reconnaissance) is where every real-world breach starts. A single exposed `.env` file on GitHub has caused multi-million dollar breaches.

**Tools to Master:** `Nmap` `Amass` `Subfinder` `theHarvester` `Shodan CLI` `dnsrecon`

---

### 2.2 Network Attacks

**Concept:** Network-Level Exploitation and Traffic Manipulation

**Technical Depth:**
- ARP spoofing and MITM: intercepting LAN traffic, SSL stripping
- VLAN hopping: double tagging, switch spoofing
- Sniffing: capturing credentials from Telnet, FTP, HTTP, SMTP
- Service exploitation: EternalBlue (MS17-010), BlueKeep — understanding the vuln, not just running Metasploit
- Password attacks: Hydra, Medusa for SSH, RDP, SMB, FTP brute-forcing
- Wireless: WPA2 4-way handshake capture, offline cracking with Hashcat, PMKID attack, evil twin AP

**Labs:**

| Resource | Focus |
|---|---|
| Metasploitable 2/3 | Deliberately vulnerable targets |
| HackTheBox: "Blue" (EternalBlue), "Legacy" | SMB exploits |
| Ettercap, Bettercap | MITM lab work |

---

### 2.3 Web Application Security (AppSec Core)

**OWASP Top 10 — Full Technical Exploitation and Defense**

Each section below is a separate mastery unit.

---

#### 2.3.1 Injection Attacks

**OWASP A03:2021**

**Technical Depth:**
- SQLi: error-based, blind boolean, blind time-based, UNION-based, out-of-band
- WAF bypass: comment variations, encoding, case manipulation, chunked transfer
- Command injection: `;`, `&&`, `||`, `|`, backtick execution, blind via time delays
- NoSQL injection: MongoDB operator injection (`$where`, `$gt`, `$regex`)
- LDAP injection: authentication bypass, information disclosure
- Remediation: parameterized queries, ORM usage, input validation — implement in code

```sql
-- Vulnerable query (never do this)
SELECT * FROM users WHERE username = '" + userInput + "';

-- Secure parameterized query
SELECT * FROM users WHERE username = ?;
```

**Labs:** PortSwigger "SQL Injection" (all 18 labs) | DVWA | Juice Shop | WebGoat

---

#### 2.3.2 Authentication and Session Attacks

**OWASP A07:2021**

**Technical Depth:**
- Session fixation, session hijacking via XSS, cookie theft
- JWT: `alg:none` attack, RS256 to HS256 confusion, weak secret brute-forcing, `kid` header injection
- OAuth 2.0: open redirect abuse, CSRF in OAuth flow, token leakage in referrer headers
- Password reset flow attacks: predictable tokens, host header injection
- Account enumeration via timing differences, error messages, response sizes
- MFA bypasses: OTP reuse, backup code exposure

**Labs:** PortSwigger "Authentication" (all 14 labs) | PortSwigger "JWT Attacks" (all 8 labs) | Juice Shop

---

#### 2.3.3 Cross-Site Scripting (XSS)

**OWASP A03:2021**

**Technical Depth:**
- Reflected XSS: input reflection, filter bypass (encoding, polyglots, HTML entities)
- Stored XSS: persistent database vectors, admin panel impact, worm propagation
- DOM-based XSS: `document.write`, `innerHTML`, `eval`, `location.hash` sinks
- Advanced: XSS to CSRF, XSS to session hijacking, XSS to internal port scanning via `fetch`
- CSP bypass: `unsafe-inline`, `unsafe-eval`, JSONP endpoints, script gadgets, nonce bypass

```javascript
// DOM-based XSS sink example — never pass user input to these
document.write(location.hash);
element.innerHTML = userInput;
eval(userControlledData);
```

**Labs:** PortSwigger "Cross-Site Scripting" (all 30 labs including DOM and CSP bypass) | Juice Shop

---

#### 2.3.4 Broken Access Control

**OWASP A01:2021 (Number 1)**

**Technical Depth:**
- IDOR: sequential ID manipulation, GUID prediction, hash cracking for IDs
- Horizontal privilege escalation: accessing other users' data at same privilege level
- Vertical privilege escalation: accessing admin functions as a regular user
- Mass assignment: parameter pollution to set `isAdmin=true`, `role=admin`
- Path traversal: `../` sequences, null byte injection, URL encoding bypasses
- BOLA (Broken Object Level Authorization): API-specific IDOR dominant in REST APIs
- JWT `sub` claim manipulation to access other accounts

**Labs:** PortSwigger "Access Control" (all 13 labs) | OWASP crAPI | Juice Shop

---

#### 2.3.5 Security Misconfiguration and XXE

**OWASP A05:2021**

**Technical Depth:**
- XXE: file read, SSRF via XXE, blind XXE with out-of-band exfiltration, XXE via file upload (SVG, DOCX, XLSX)
- SSRF: accessing AWS metadata at `169.254.169.254`, bypassing filters via redirect chains and DNS rebinding
- Security misconfigs: default credentials, debug endpoints, stack trace exposure, directory listing
- Cloud misconfigs: public S3 buckets, exposed Azure Blob storage, GCP bucket ACLs
- Missing HTTP security headers: HSTS, X-Frame-Options, CORS, Referrer-Policy

```xml
<!-- XXE payload — external entity reading /etc/passwd -->
<?xml version="1.0"?>
<!DOCTYPE foo [<!ENTITY xxe SYSTEM "file:///etc/passwd">]>
<root>&xxe;</root>
```

**Labs:** PortSwigger "XXE Injection" (all 9 labs) | PortSwigger "SSRF" (all 7 labs)

---

#### 2.3.6 Cryptographic Failures

**OWASP A02:2021**

**Technical Depth:**
- Identifying weak algorithms: MD5, SHA1, DES, ECB mode — why each is broken
- Padding oracle attacks: CBC mode decryption, POODLE, BEAST
- Hash cracking: rainbow tables, salted vs unsalted hashes, cost factors in bcrypt/argon2
- TLS misconfigurations: DROWN, ROBOT, BEAST, Heartbleed (CVE-2014-0160)
- Data exposure: plaintext passwords in logs, PII in URL parameters, unencrypted database fields
- Insecure random number generation: predictable session tokens, API keys

**Labs:** CryptoHack (`cryptohack.org`) | PortSwigger "Cryptography" | Hashcat practice

---

#### 2.3.7 Advanced AppSec Topics

**Technical Depth:**
- SSTI: Jinja2, Twig, Freemarker — identifying template engines, RCE payloads, sandbox escape
- Insecure Deserialization: Java gadget chains (ysoserial), PHP object injection, Python pickle RCE
- Race Conditions: TOCTOU vulnerabilities in financial transactions, coupon reuse, limit bypass
- WebSocket Security: hijacking, injection, authentication bypass
- GraphQL: introspection abuse, batch query DoS, field-level authorization bypass
- HTTP Request Smuggling: CL-TE, TE-CL desync, cache poisoning
- Prototype Pollution: JavaScript client-side and server-side

> [!WARNING]
> These are the high-severity vulnerabilities that separate junior testers from senior engineers. SSTI leads to direct RCE. Deserialization caused the Equifax breach (147M records). These appear in senior AppSec interviews.

**Labs:** PortSwigger "SSTI" (all 7) | "Insecure Deserialization" (all 10) | "HTTP Request Smuggling" (all 22)

---

### 2.4 System Exploitation

**Concept:** Vulnerability Research, Exploit Development, and Post-Exploitation

**Technical Depth:**
- Metasploit Framework: architecture (modules, payloads, handlers), writing custom modules
- Manual exploitation: using and modifying public PoC code without Metasploit
- Buffer overflows (32-bit Linux): stack layout, finding offset with `pattern_create`, controlling EIP, ret2libc
- Shellcode: staged vs stageless payloads, NASM basics
- Post-exploitation: Meterpreter, pivoting (`route`, `socks4a`), port forwarding, file exfiltration
- Credential harvesting: `hashdump`, Mimikatz (`sekurlsa::logonpasswords`, `lsadump::sam`), LSASS dump
- Linux privesc: SUID abuse, sudo misconfig, writable `/etc/passwd`, cron jobs, PATH hijacking
- Windows privesc: unquoted service paths, token impersonation, AlwaysInstallElevated, Potato attacks

```bash
# Finding SUID binaries for privilege escalation
find / -perm -4000 -type f 2>/dev/null

# Mimikatz credential dump (lab only)
sekurlsa::logonpasswords
lsadump::sam
```

**Labs:** TryHackMe "Buffer Overflow Prep" | HackTheBox "Lame", "Legacy", "Devel", "Grandpa" | PWNCollege

---

### 2.5 Active Directory Attacks

**Concept:** AD Enumeration, Credential Attacks, and Domain Dominance

**Technical Depth:**
- AD enumeration: BloodHound/SharpHound — graph-based attack path analysis, PowerView cmdlets
- Kerberoasting: requesting TGS for SPNs, extracting and cracking service account hashes offline
- ASREPRoasting: attacking accounts with pre-authentication disabled
- Pass-the-Hash (PtH): NTLM hash reuse without cracking, SMBexec, WMIexec, PSexec
- Pass-the-Ticket (PtT): Kerberos TGT/TGS ticket injection with Mimikatz
- Golden Ticket: forging TGTs with the KRBTGT hash — domain persistence
- DCSync: replicating domain controller to extract all hashes without local access
- ACL/ACE abuse: WriteDACL, GenericAll, GenericWrite — abusing AD permissions

```bash
# Kerberoasting with Impacket
python3 GetUserSPNs.py domain.local/user:password -dc-ip 192.168.1.1 -request

# ASREPRoasting
python3 GetNPUsers.py domain.local/ -usersfile users.txt -no-pass
```

> [!IMPORTANT]
> **The Security Why:** The SolarWinds attack used Golden Tickets. MITRE ATT&CK TA0006 (Credential Access) and TA0008 (Lateral Movement) are dominated by AD techniques.

**Labs:** Build your own AD lab (Windows Server 2019 DC + 2x Windows 10 Pro) | HackTheBox "Active", "Forest", "Sauna", "Resolute"

---

## 🛡️ Phase 3: Defensive Engineering

**Duration:** 8 to 10 Weeks

**Goal:** Mirror every Phase 2 attack with a detection rule and defensive control. Purple team mindset.

---

### 3.1 Security Operations and SIEM

**Concept:** Log Analysis, SIEM Architecture, and Detection Engineering

**Critical Windows Event IDs:**

| Event ID | Meaning |
|---|---|
| `4624` | Successful logon |
| `4625` | Failed logon |
| `4688` | Process creation |
| `4776` | NTLM authentication |
| `4768/4769` | Kerberos TGT/TGS request |
| `7045` | New service installed |
| `4698` | Scheduled task created |

**Technical Depth:**
- Log sources: Windows Event Logs, Linux `auth.log`/`syslog`, web server logs, DNS logs, firewall logs
- Sysmon: install, configure, understand all 30 event types (Event ID 1: process, 3: network, 8: CreateRemoteThread, 10: ProcessAccess)
- SIEM platforms: Splunk (SPL), Elastic Stack (ECS, KQL), Microsoft Sentinel (KQL)
- Sigma rule format — convert Sigma to SIEM-specific query language
- Log aggregation pipeline: Beats → Logstash → Elasticsearch → Kibana
- Alert triage: true positive vs false positive, alert fatigue, priority tuning

```yaml
# Sigma rule example — detecting LSASS access (Mimikatz indicator)
title: LSASS Memory Access
status: experimental
logsource:
    product: windows
    category: process_access
detection:
    selection:
        TargetImage|endswith: '\lsass.exe'
        GrantedAccess: '0x1010'
    condition: selection
```

**Labs:** TryHackMe "Splunk: Basics", "Investigating with ELK 101", "Sysmon" | HELK Project | Sigma GitHub

---

### 3.2 Threat Hunting

**Concept:** Proactive Threat Hunting Using MITRE ATT&CK

**Key TTPs to Hunt:**

| ATT&CK TTP | Signal | Hunt Query Focus |
|---|---|---|
| T1003 (Credential Dumping) | LSASS access, SAM hive reads | ProcessAccess to lsass.exe |
| T1059 (Scripting) | PowerShell invocations, encoded commands | Encoded `-enc` parameters |
| T1071 (C2 Protocol) | Beaconing in DNS, HTTP, HTTPS | Periodic outbound connections |
| T1021 (Lateral Movement) | Unusual SMB, WMI, PSexec patterns | Network logon events |
| T1543 (System Process) | New services, scheduled tasks | Event ID 7045, 4698 |

**Labs:** ATT&CK Navigator | ThreatHunter-Playbook (GitHub) | Splunk BOTS (Boss of the SOC) | EVTX-ATTACK-SAMPLES

---

### 3.3 Digital Forensics and Incident Response (DFIR)

**Concept:** Evidence Acquisition, Forensic Analysis, and Incident Handling

**Technical Depth:**
- Disk Forensics: chain of custody, `dd`/FTK Imager, Autopsy, MFT analysis, deleted file recovery
- Memory Forensics: Volatility 3 — `pslist`, `netscan`, `cmdline`, `malfind`, `dlllist`
- Network Forensics: PCAP analysis in Wireshark, Zeek for network logging
- Artifact Analysis: Windows prefetch, shimcache, amcache, LNK files, browser history
- Malware Triage: static analysis (strings, PE header, VirusTotal), dynamic analysis (any.run, Cuckoo)
- IR Process: PICERL framework (Preparation, Identification, Containment, Eradication, Recovery, Lessons Learned)
- Ransomware IR: isolating infected systems, identifying patient zero, evidence preservation

```bash
# Volatility 3 — detect injected code in memory
python3 vol.py -f memory.dmp windows.malfind

# Extract network connections from memory
python3 vol.py -f memory.dmp windows.netscan
```

**Tool Stack:** `Autopsy` `Volatility 3` `Wireshark` `Eric Zimmerman Tools` `REMnux Linux`

**Labs:** TryHackMe "Volatility", "Autopsy", "Redline" | CyberDefenders | BlueTeamLabs Online

---

### 3.4 Security Architecture and Hardening

**Concept:** Implementing Defense-in-Depth Controls Mapped to NIST 800-53

**Technical Depth:**
- Network segmentation: VLANs, micro-segmentation, Zero Trust Network Architecture (ZTNA)
- Endpoint hardening: CIS Benchmarks for Windows/Linux
- Application hardening: CSP, HSTS, X-Frame-Options, WAF configuration, input validation at code level
- Identity hardening: MFA, Privileged Access Workstations (PAWs), AD tiering model
- Vulnerability Management: CVE/CVSS scoring, patch prioritization, scan-to-patch SLAs
- Secret management: HashiCorp Vault, AWS Secrets Manager — eliminating hardcoded credentials
- Container security: non-root containers, read-only filesystems, seccomp, Kubernetes RBAC, Trivy scanning

**Labs:** CIS Benchmarks (free PDF) | AWS 3-tier app with GuardDuty + CloudTrail | HashiCorp Vault local install

---

## 🟣 Phase 4: Purple Teaming and Advanced Specializations

**Duration:** 8 to 10 Weeks

**Goal:** Integrate offensive and defensive knowledge into a unified professional practice.

---

### 4.1 Purple Team Operations

**Concept:** ATT&CK-Mapped Adversary Simulation and Detection Validation

**Technical Depth:**
- Purple team methodology: coordinated red/blue exercises vs uncoordinated red team
- Atomic Red Team: executing specific ATT&CK technique tests, validating SIEM coverage
- VECTR: tracking purple team exercises, documenting detection coverage
- Adversary emulation: APT29, FIN7 emulation using ATT&CK Evaluations methodology
- Gap analysis: ATT&CK Navigator overlay — covered vs uncovered techniques
- Breach and Attack Simulation (BAS) tools: Caldera, Prelude Operator
- Building a purple team report: executive summary + technical evidence + detection coverage metrics

**Labs:** Atomic Red Team (GitHub) | CALDERA (MITRE Engenuity) | VECTR (vectr.io) | TryHackMe "Purple Team" pathway

---

### 4.2 Cloud Security

**Concept:** AWS/Azure Cloud Attack and Defense

**Technical Depth:**
- AWS attacks: IAM privilege escalation, S3 bucket attacks, Lambda abuse, EC2 metadata SSRF (`169.254.169.254`), CloudTrail evasion
- Azure attacks: password spray, token theft, PRT theft, Managed Identity abuse
- Cloud IAM: principle of least privilege, cross-account roles
- Cloud forensics: CloudTrail analysis, S3 access logs, VPC Flow Logs
- Kubernetes attacks: RBAC misconfig, service account token theft, container escape, etcd access

> [!IMPORTANT]
> **The Security Why:** 85%+ of enterprise workloads are in the cloud by 2026. IAM misconfiguration has caused the largest cloud breaches. This is a fast-growing, high-salary specialization.

**Labs:** CloudGoat (Rhino Security Labs) | flaws.cloud | flaws2.cloud | CONVEX (Azure) | PMapper

---

### 4.3 Secure Code Review

**Concept:** Manual and Automated Source Code Security Analysis

**Dangerous Function Patterns to Identify:**

```python
# Python — dangerous functions
eval(user_input)
exec(user_input)
os.system(user_input)
subprocess.call(user_input, shell=True)
pickle.loads(user_data)  # Deserialization RCE
```

```javascript
// JavaScript — dangerous sinks
element.innerHTML = userInput;        // XSS
document.write(userInput);            // XSS
eval(userInput);                      // Code injection
```

**Technical Depth:**
- SAST tools: Semgrep (writing custom rules), Bandit (Python), SonarQube, CodeQL
- Dependency scanning: OWASP Dependency-Check, Snyk, `npm audit`
- Secrets scanning: TruffleHog, GitLeaks — finding exposed secrets in repositories
- Threat modeling: STRIDE, PASTA, attack trees — modeling threats during design phase
- DAST integration: OWASP ZAP, Burp Suite Enterprise in CI/CD pipeline

**Labs:** Semgrep playground | OWASP Code Review Guide (free PDF) | DVWA source code review before exploiting

---

### 4.4 API Security

**Concept:** REST and GraphQL API Security Testing — OWASP API Top 10 (2023)

| OWASP API Risk | Description |
|---|---|
| API1: BOLA | Broken Object Level Authorization — accessing other users' objects |
| API2: Broken Authentication | Weak API key management, JWT flaws |
| API3: Broken Object Property Level Auth | Mass assignment, excessive data exposure |
| API4: Unrestricted Resource Consumption | No rate limiting, DoS via excessive queries |
| API5: BFLA | Broken Function Level Authorization — horizontal privilege escalation |
| API6: Unrestricted Sensitive Business Flows | Bypassing intended business logic limits |
| API7: SSRF | Server-Side Request Forgery via API parameters |
| API8: Security Misconfiguration | Default configs, exposed Swagger/GraphQL introspection |
| API9: Improper Inventory Management | Shadow APIs, undocumented endpoints |
| API10: Unsafe API Consumption | Trusting third-party API responses without validation |

**Labs:** OWASP crAPI (Docker) | DVWS | vAPI (GitHub: roottusk/vapi) | TryHackMe "OWASP API Security Top 10"

---

## 📜 Phase 5: Certifications, Portfolio, and Job Preparation

**Duration:** 4 to 6 Weeks active prep (run parallel to Phases 3 and 4)

### Certification Roadmap

| Certification | Focus | Priority | Provider |
|---|---|---|---|
| `eJPT` | Junior Penetration Testing | Start here | eLearnSecurity |
| `CompTIA Security+` | Broad security fundamentals / HR filter | Early | CompTIA |
| `PNPT` | Practical Network Penetration Testing | Mid-level | TCM Security |
| `eWPTXv2` | Web App Penetration Testing Expert | AppSec specialist | eLearnSecurity |
| `OSCP` | Offensive Security Certified Professional | Industry gold standard | Offensive Security |
| `CRTO` | Certified Red Team Operator | Active Directory / C2 | Zero-Point Security |
| `GWEB` | GIAC Web Application Pentester | AppSec + Blue | SANS |
| `AWS Security Specialty` | Cloud security | Cloud path | AWS |

**Recommended Path by Goal:**
- **AppSec Engineer:** Security+ → eWPTXv2 → GWEB → OSCP
- **Red Team:** eJPT → PNPT → CRTO → OSCP
- **Purple Team / Detection:** Security+ → BTL1 → CRTO → OSCP
- **Cloud Security:** AWS SAA → AWS Security Specialty → OSCP

---

### Portfolio — What Actually Gets You Hired

> [!IMPORTANT]
> One real bug bounty submission (even P4) is worth more than 50 CTF completions on a resume.

| Portfolio Item | What to Build |
|---|---|
| **Bug Bounty Writeups** | HackerOne or Bugcrowd submissions. Document every finding including non-accepted ones. |
| **CVE Research** | Find a vulnerability in an open-source project. Responsible disclosure, CVE assignment. |
| **GitHub: Custom Security Tool** | Automated subdomain recon pipeline, SSRF scanner, or JWT auditor in Python. |
| **GitHub: Detection Rules** | Sigma rules mapped to ATT&CK techniques with test cases. |
| **Technical Blog** | 10 in-depth articles. Each explains an attack from exploit to detection. |
| **Lab Documentation** | Document your AD lab setup, attacks run, and SIEM queries written. Screenshots and configs. |
| **HTB/THM Profile** | Pro Hacker rank on HackTheBox. Top 10% on TryHackMe. |

---

### Interview Preparation

**AppSec Interviews:**
- "Walk me through exploiting a blind SQL injection from discovery to data extraction"
- "How does a padding oracle attack work mathematically?"
- "What is the difference between BOLA and BFLA?"
- "How would you test an OAuth 2.0 implementation for security issues?"

**Infrastructure / Red Team Interviews:**
- "Explain Kerberoasting from the perspective of the Windows authentication protocol"
- "You have a low-privilege shell on a Linux box. Walk me through privilege escalation methodology"
- "How does DCSync work and what AD permissions does it require?"

**Blue Team / Detection Interviews:**
- "What Windows Event IDs would you alert on for a Pass-the-Hash attack?"
- "How would you detect Kerberoasting in your SIEM?"
- "Write a Sigma rule for detecting LSASS memory dumping"

---

## 🔁 Phase 6: Continuous Development

**Duration:** Ongoing. This phase never ends.

### Staying Current

| Resource | Frequency |
|---|---|
| NVD/CVE Database (nvd.nist.gov) | Weekly review of high/critical CVEs |
| MITRE ATT&CK Updates | Bi-annual major releases — review all additions |
| SANS Internet Stormcast | Daily 5-minute podcast |
| PortSwigger Research Blog | Best AppSec research publication |
| Project Zero Blog | Advanced zero-day research |
| BleepingComputer / The Hacker News | Daily breach and vulnerability news |

**Communities:** Discord (TryHackMe, HackTheBox, TCM Security, NahamSec) | Reddit (`r/netsec`, `r/netsecstudents`, `r/blueteamsec`)

---

### Advanced Research Tracks (Post Job-Ready — Choose ONE)

| Track | Core Skills | Tools |
|---|---|---|
| Exploit Development | Binary exploitation, kernel bugs, browser bugs | pwndbg, ROPgadget, angr, IDA Pro/Ghidra |
| Malware Analysis / RE | Static/dynamic analysis, unpacking, deobfuscation | x64dbg, IDA Pro, FLARE VM, Ghidra |
| Cloud-Native Security | AWS/Azure internals, serverless, CSPM | Pacu, ScoutSuite, Prowler |
| Mobile AppSec | Android/iOS analysis, Frida, traffic interception | Frida, Objection, Apktool, jadx |
| Red Team Infrastructure | C2 frameworks, malleable profiles, detection evasion | Cobalt Strike, Havoc C2, Sliver |
| Detection Engineering | SIEM engineering, custom detection logic, threat hunting | Elastic, Sentinel, Splunk ES |

---

## 🧪 Vulnerable Lab Environments

> [!WARNING]
> Install these locally. No excuses. Labs are not optional — they are the core of this roadmap.

| Environment | Type | Install Method | Focus |
|---|---|---|---|
| Metasploitable 2 | Linux VM | Download OVA | Network services exploitation |
| Metasploitable 3 | Windows VM | Vagrant | Windows exploitation, web apps |
| DVWA | Web App | Docker / XAMPP | OWASP Top 10 basics |
| Juice Shop (OWASP) | Web App | `docker run -d -p 3000:3000 bkimminich/juice-shop` | Full OWASP Top 10 + API |
| WebGoat (OWASP) | Web App | Docker | Guided AppSec training |
| Windows 7 SP1 (x86) | VM | Manual install | Legacy exploits, EternalBlue |
| Windows Server 2019 | VM | Microsoft Eval download | AD attacks |
| crAPI | API | Docker Compose | API security |
| CloudGoat | AWS | Terraform | Cloud attack and defense |
| VulnHub machines | Various VMs | vulnhub.com | Diverse targets |

---

## ⏱️ 90-Day Quick-Start Schedule

| Week | Focus | Daily Time |
|---|---|---|
| 1 to 2 | Phase 1: Networking + Linux (OTW Bandit complete) | 2 to 3 hrs |
| 3 to 4 | Phase 1: Windows Internals + Python scripting | 2 to 3 hrs |
| 5 to 6 | Phase 2: Recon + Network attacks (Metasploitable 2) | 3 hrs |
| 7 to 9 | Phase 2: Web AppSec — SQLi, XSS, Auth (PortSwigger + Juice Shop) | 3 to 4 hrs |
| 10 to 11 | Phase 2: System exploitation (Metasploitable 3 + Windows 7) | 3 to 4 hrs |
| 12 | Phase 2: Active Directory attacks (home AD lab) | 4 hrs |
| 13 to 14 | Phase 3: ELK setup, log analysis, detection rule writing | 3 hrs |
| 15 to 16 | Phase 3: DFIR (Volatility + Autopsy on challenge images) | 3 hrs |
| 17 to 18 | Phase 4: Purple team exercises (Atomic Red Team in lab) | 3 to 4 hrs |

---

## 🔗 Additional Resources

- 📺 **Watch the Series:** [Cybersecurity Deep Dives in Urdu/Hindi](https://www.youtube.com/@MuhammadAqibTayyab)
- 🛡️ **Previous Module:** [OSI Model: Network Architecture & Security Deep-Dive](https://github.com/AqibTayyab/OSI-Model-Security-Deep-Dive)
- 🌐 **Previous Module:** [TCP & UDP: Protocol Deep-Dive](https://github.com/AqibTayyab/TCP-UDP-Protocol-Deep-Dive)
- 💼 **Connect:** [LinkedIn: Muhammad Aqib Tayyab](https://www.linkedin.com/in/muhammad-aqib-tayyab-ethical-hacker/)

---

## 🙋‍♂️ Author

**Muhammad Aqib Tayyab** — AppSec & Purple Team Student | Certified Ethical Hacker | Bug Bounty Hunter

I am an undergraduate **BS-IT student at NUML, Pakistan**, pursuing a *"Learning in Public"* philosophy to document my technical cybersecurity journey and build high-quality, accessible resources for the community.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Muhammad_Aqib_Tayyab-0077B5?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/muhammad-aqib-tayyab-ethical-hacker/)
[![YouTube](https://img.shields.io/badge/YouTube-@MuhammadAqibTayyab-FF0000?style=for-the-badge&logo=youtube)](https://www.youtube.com/@MuhammadAqibTayyab)
[![GitHub](https://img.shields.io/badge/GitHub-AqibTayyab-181717?style=for-the-badge&logo=github)](https://github.com/AqibTayyab)

---

> *Built on: OWASP WSTG v4.2, OWASP API Top 10 2023, MITRE ATT&CK v14, NIST SP 800-53 Rev 5, NIST SP 800-61 Rev 2, SANS Institute Curriculum*

> *Part of the **Learning in Public** initiative — providing practical cybersecurity tutorials for the Urdu/Hindi-speaking community.*

`#Cybersecurity` `#SecurityEngineer` `#AppSec` `#PurpleTeam` `#EthicalHacking` `#OWASP` `#MitreAttack` `#PenetrationTesting` `#LearningInPublic` `#Pakistan` `#NUML`
