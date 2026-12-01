## Day 1 – Cybersecurity Overview: Concepts, Threats & Vulnerabilities

**What I studied:** What cybersecurity is and why it matters; the difference between assets, threats, vulnerabilities and risk.

**Key learnings**
- **Threat** = anything that can harm an asset (hacker, malware, insider, natural disaster).
- **Vulnerability** = a weakness (unpatched software, weak password, misconfiguration).
- **Risk** = likelihood × impact when a threat exploits a vulnerability.
- Threat actors: script kiddies, hacktivists, cybercriminals, insiders, nation-state groups.

```mermaid
flowchart LR
    A[Threat Actor] -->|exploits| B[Vulnerability]
    B -->|exposes| C[Asset]
    C -->|results in| D[Risk / Impact]
    E[Security Controls] -.->|reduce| B
```

**Outcome:** I can explain threat, vulnerability and risk with real examples.

---

## Day 2 – Types of Cyber Attacks

**What I studied:** Phishing, DoS/DDoS, APT and malware attacks.

**Key learnings**
- **Phishing:** fake emails/sites that steal credentials (variants: spear phishing, whaling, smishing, vishing).
- **DoS / DDoS:** flooding a service so legitimate users cannot reach it.
- **APT (Advanced Persistent Threat):** long-term, stealthy, targeted intrusion, usually well funded.
- **Malware:** viruses, worms, trojans, ransomware, spyware.
- Other attacks: Man-in-the-Middle, SQL injection, XSS, brute force.

```mermaid
flowchart LR
    A[Attacker sends fake email] --> B[User clicks link]
    B --> C[Fake login page]
    C --> D[Credentials stolen]
    D --> E[Account takeover]
```

**Outcome:** I can identify common attack types and their warning signs.

---

## Day 3 – The CIA Triad

**What I studied:** The three core goals of information security.

**Key learnings**
- **Confidentiality** – only authorised people see data (encryption, access control, MFA).
- **Integrity** – data stays accurate and unaltered (hashing, digital signatures, checksums).
- **Availability** – systems and data are accessible when needed (backups, redundancy, DDoS protection).
- Every attack can be mapped to the part of the triad it breaks (e.g., ransomware → availability).

![CIA Triad](images/cia-triad.svg)

**Outcome:** I can map any security incident to the CIA triad.

---

## Day 4 – Cybersecurity Frameworks: NIST & ISO 27001

**What I studied:** Industry frameworks that organise security practice.

**Key learnings**
- **NIST Cybersecurity Framework** core functions: **Identify → Protect → Detect → Respond → Recover** (CSF 2.0 adds **Govern**).
- **ISO/IEC 27001** is an international standard for an Information Security Management System (ISMS); organisations can be certified.
- Frameworks give a common language, repeatable controls and audit-ready evidence.

```mermaid
flowchart LR
    G[Govern] --> I[Identify] --> P[Protect] --> D[Detect] --> R[Respond] --> RC[Recover]
    RC -.-> I
```

**Outcome:** I understand how NIST and ISO 27001 differ and where each is used.

---

## Day 5 – Introduction to Linux: OS Overview & Command Line Basics

**What I studied:** Why security professionals use Linux (Kali, Ubuntu), the filesystem layout and the shell.

**Key learnings**
- Everything is a file; the filesystem starts at `/` (root).
- Important directories: `/etc` (configs), `/var/log` (logs), `/home` (users), `/bin` & `/usr/bin` (commands), `/tmp`.

**Commands practised**
```bash
pwd; ls -la; cd /var/log; cat /etc/os-release
man nmap; uname -a; whoami; id
grep "Failed" /var/log/auth.log | head
```

```mermaid
graph TD
    R["/"] --> etc["/etc configs"]
    R --> var["/var"] --> log["/var/log logs"]
    R --> home["/home users"]
    R --> bin["/bin, /usr/bin"]
    R --> tmp["/tmp"]
```

**Outcome:** I can navigate Linux and read system information from the terminal.

---

## Day 6 – Linux File Management, Permissions, Users & Groups

**What I studied:** Creating/moving/deleting files, permission bits, ownership, user and group administration.

**Key learnings**
- Permission string `-rwxr-xr--` = owner `rwx` (7), group `r-x` (5), others `r--` (4) → `chmod 754 file`.
- Read = 4, Write = 2, Execute = 1.
- Users are stored in `/etc/passwd`, password hashes in `/etc/shadow`, groups in `/etc/group`.
- Principle of least privilege: use `sudo` instead of logging in as root.

**Commands practised**
```bash
touch a.txt; mkdir lab; cp a.txt lab/; mv a.txt b.txt; rm b.txt
chmod 640 secret.txt; chown alice:dev secret.txt
sudo useradd -m bob; sudo passwd bob; sudo groupadd dev; sudo usermod -aG dev bob
```

| Value | Binary | Meaning |
|---|---|---|
| 7 | 111 | rwx |
| 6 | 110 | rw- |
| 5 | 101 | r-x |
| 4 | 100 | r-- |
| 0 | 000 | --- |

**Outcome:** I can secure files with correct permissions and manage users/groups.

---

## Day 7 – Basic Linux Security Tools: iptables, Nmap, Wireshark

**What I studied:** Host firewall rules, port scanning and packet capture.

**Key learnings**
- **iptables** filters packets using chains (INPUT, OUTPUT, FORWARD) and targets (ACCEPT, DROP, REJECT).
- **Nmap** discovers hosts, open ports, services and OS versions.
- **Wireshark** captures and dissects packets using display filters.

**Commands practised**
```bash
sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT
sudo iptables -A INPUT -p tcp --dport 23 -j DROP
sudo iptables -L -n -v
nmap -sS -sV -p 1-1000 192.168.56.101      # lab VM only
# Wireshark display filters:  http   |   tcp.port == 443   |   ip.addr == 192.168.56.101
```

```mermaid
flowchart LR
    P[Incoming packet] --> R1{Rule 1 match?}
    R1 -- yes --> A[ACCEPT / DROP]
    R1 -- no --> R2{Rule 2 match?}
    R2 -- yes --> A
    R2 -- no --> DP[Default policy]
```

**Outcome:** I can write basic firewall rules, scan a lab host and read captured traffic.

---

## Day 8 – Windows Basics: OS Overview & Architecture

**What I studied:** Windows architecture and where security fits in.

**Key learnings**
- Two modes: **User mode** (apps) and **Kernel mode** (drivers, HAL, executive).
- Key components: NTFS, Active Directory, Windows Defender, Windows Firewall, UAC, BitLocker.
- Core processes: `lsass.exe` (authentication), `services.exe`, `svchost.exe`, `explorer.exe`.

```mermaid
graph TD
    A[User Mode: Apps, Services, Subsystems] --> B[System Call Interface]
    B --> C[Kernel Mode: Executive, Kernel, Drivers]
    C --> D[HAL]
    D --> E[Hardware]
```

**Outcome:** I understand how Windows is structured and which components matter for security.

---

## Day 9 – User Privileges, Registry & Event Logs

**What I studied:** Account types, UAC, the Registry and Windows logging.

**Key learnings**
- Account types: Standard, Administrator, SYSTEM; **UAC** prompts before elevation.
- **Registry hives:** HKLM, HKCU, HKCR, HKU, HKCC. Malware persistence often uses `...\CurrentVersion\Run`.
- **Event Viewer logs:** Security, System, Application.
- Useful Event IDs: **4624** (logon success), **4625** (logon failed), **4672** (special privileges), **4688** (process created), **1102** (audit log cleared).

**Commands practised**
```powershell
whoami /priv
net user; net localgroup administrators
reg query HKLM\Software\Microsoft\Windows\CurrentVersion\Run
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4625} -MaxEvents 10
```

**Outcome:** I can review privileges, registry autoruns and failed-login events.

---

## Day 10 – Windows Security Tools: Procmon & PsExec

**What I studied:** Sysinternals tools for monitoring and remote execution.

**Key learnings**
- **Process Monitor (Procmon)** records file, registry, process and network activity in real time; filters narrow it to one process (e.g., `Process Name is suspicious.exe`).
- **PsExec** runs commands on remote Windows systems. Admins use it legitimately, attackers abuse it for lateral movement, so it should be monitored and restricted.
- Related Sysinternals tools: Process Explorer, Autoruns, TCPView.

**Commands practised (lab only)**
```cmd
psexec \\LAB-WIN01 -u labadmin cmd
psexec \\LAB-WIN01 ipconfig /all
```

**Outcome:** I can trace what a program does on Windows and understand how PsExec is abused.

---

## Day 11 – Networking Basics: OSI & TCP/IP Models

**What I studied:** The 7-layer OSI model and the 4-layer TCP/IP model.

**Key learnings**
- Memory trick (7→1): **A**ll **P**eople **S**eem **T**o **N**eed **D**ata **P**rocessing.
- Data units: Segment (L4), Packet (L3), Frame (L2), Bits (L1).
- Attacks per layer: L2 – ARP spoofing; L3 – IP spoofing; L4 – SYN flood; L7 – SQLi, XSS.

![OSI vs TCP/IP](images/osi-tcpip.svg)

**Outcome:** I can place any protocol or attack at the correct layer.

---

## Day 12 – Protocols: IP, TCP, UDP, HTTP

**What I studied:** How core protocols behave.

**Key learnings**
- **IP** – addressing and routing (IPv4/IPv6, subnetting).
- **TCP** – reliable, connection-oriented (3-way handshake). **UDP** – fast, connectionless (DNS, streaming).
- **HTTP** (port 80) is plain text; **HTTPS** (443) uses TLS. Common methods: GET, POST. Status codes: 200, 301, 403, 404, 500.
- Common ports: 21 FTP, 22 SSH, 23 Telnet, 25 SMTP, 53 DNS, 80 HTTP, 443 HTTPS, 3389 RDP.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: SYN
    S->>C: SYN-ACK
    C->>S: ACK
    Note over C,S: Connection established
```

**Outcome:** I can read a TCP handshake in Wireshark and explain TCP vs UDP.

---

## Day 13 – Network Devices: Routers, Switches, Firewalls, IDS/IPS

**Key learnings**
- **Switch** (L2) forwards frames by MAC address; **Router** (L3) forwards packets between networks by IP.
- **Firewall** controls traffic by rules; **IDS** detects and alerts; **IPS** detects and blocks.
- Typical design: Internet → Firewall → DMZ (public servers) → Internal LAN.

```mermaid
graph LR
    I((Internet)) --> FW[Firewall]
    FW --> DMZ[DMZ: Web / Mail servers]
    FW --> R[Router] --> SW[Switch] --> LAN[Internal PCs]
    SW -.mirror port.-> IDS[IDS Sensor]
```

**Outcome:** I understand the role and placement of each network device.

---

## Day 14 – Network Security Basics: Firewall Types

**Key learnings**
- **Packet filtering** – checks IP/port/protocol per packet, fast but no context.
- **Stateful inspection** – tracks connection state, so replies are allowed only for requests that were made.
- **Proxy / Application firewall** – works at L7, hides internal hosts, inspects content.
- **NGFW** adds deep packet inspection, application awareness and threat intelligence.

| Type | OSI Layer | Strength | Weakness |
|---|---|---|---|
| Packet filter | 3–4 | Fast, simple | No state, easy to bypass |
| Stateful | 3–4 | Connection-aware | Not content-aware |
| Proxy | 7 | Deep inspection | Slower |

**Outcome:** I can choose the right firewall type for a scenario.

---

## Day 15 – IDS/IPS Concepts & Configuration

**Key learnings**
- **Detection methods:** signature-based (known attacks), anomaly-based (deviation from baseline).
- **NIDS/NIPS** watch the network; **HIDS/HIPS** watch a single host.
- IDS is passive (copy of traffic); IPS is inline (can drop packets).
- Tools: Snort, Suricata. Rule example: `alert tcp any any -> $HOME_NET 22 (msg:"SSH attempt"; sid:1000001;)`
- Tune rules to reduce **false positives** and **false negatives**.

```mermaid
flowchart LR
    T[Traffic] --> IPS{IPS inline} -->|clean| N[Network]
    IPS -->|malicious| X[Dropped + Alert]
    T -.copy.-> IDS[IDS passive] -.-> AL[Alert only]
```

**Outcome:** I understand IDS vs IPS placement and how to write a basic rule.

---

## Day 16 – Cryptography: Symmetric vs Asymmetric Encryption

**Key learnings**
- **Symmetric:** one shared key, fast (AES, 3DES, ChaCha20); challenge is key distribution.
- **Asymmetric:** public/private key pair, slower (RSA, ECC); solves key exchange and enables digital signatures.
- **Hybrid** (used in TLS): asymmetric to exchange a session key, symmetric to encrypt data.

![Encryption](images/encryption.svg)

**Outcome:** I can explain when to use symmetric, asymmetric and hybrid encryption.

---

## Day 17 – Algorithms: AES, RSA, SHA-256

**Key learnings**
- **AES** – block cipher, 128-bit blocks, keys 128/192/256 bits; prefer modes like GCM.
- **RSA** – based on factoring large primes; use 2048-bit keys or more.
- **SHA-256** – one-way hash, 256-bit output; used for file integrity, certificates, blockchain. MD5/SHA-1 are broken.
- Passwords should be stored with salted slow hashes (bcrypt, Argon2).

**Commands practised**
```bash
echo -n "hello" | sha256sum
openssl enc -aes-256-cbc -pbkdf2 -in plain.txt -out cipher.enc
openssl genrsa -out private.pem 2048 && openssl rsa -in private.pem -pubout -out public.pem
```

**Outcome:** I can encrypt a file, generate RSA keys and verify file hashes.

---

## Day 18 – Wireless Network Security

**Key learnings**
- Evolution: WEP (broken) → WPA → WPA2 (AES-CCMP) → **WPA3** (SAE handshake, forward secrecy, stronger against offline cracking).
- **Rogue access point:** unauthorised AP on the network; **Evil twin:** fake AP copying a real SSID to capture credentials.
- Defences: WPA3/WPA2-Enterprise (802.1X), disable WPS, wireless IDS, regular AP audits, VPN on public Wi-Fi.

```mermaid
flowchart LR
    U[User device] -->|connects to stronger signal| E[Evil Twin AP]
    E --> A[Attacker captures traffic]
    U -.should use.-> L[Legit AP + WPA3 / VPN]
```

**Outcome:** I understand wireless threats and how to secure Wi-Fi.

---

## Day 19 – Vulnerability Management: CVE & CVSS

**Key learnings**
- **CVE** = unique ID for a public vulnerability (e.g., `CVE-2021-44228`, Log4Shell).
- **CVSS** scores severity 0–10 using exploitability and impact metrics.
- Vulnerability management cycle: Discover → Prioritise → Remediate → Verify → Report.

| Score | Severity |
|---|---|
| 0.0 | None |
| 0.1 – 3.9 | Low |
| 4.0 – 6.9 | Medium |
| 7.0 – 8.9 | High |
| 9.0 – 10.0 | Critical |

**Outcome:** I can look up a CVE and prioritise it using CVSS.

---

## Day 20 – Vulnerability Scanning Tools: Nessus, OpenVAS, Qualys

**Key learnings**
- **Nessus** – popular commercial scanner with Essentials (free) edition.
- **OpenVAS / Greenbone** – open-source scanner with large feed of tests.
- **Qualys** – cloud-based scanning and asset management.
- Scan types: authenticated vs unauthenticated, internal vs external, credentialed gives more accurate results.

| Tool | Licence | Hosting | Best for |
|---|---|---|---|
| Nessus | Commercial / free tier | On-prem | Detailed scans |
| OpenVAS | Open source | On-prem | Learning, labs |
| Qualys | Commercial | Cloud | Enterprise coverage |

**Outcome:** I can compare scanners and choose one for a scenario.

---

## Day 21 – Vulnerability Assessment Process

```mermaid
flowchart LR
    A[Define scope] --> B[Discover assets] --> C[Run scan] --> D[Analyse & remove false positives] --> E[Prioritise by CVSS + business risk] --> F[Report & remediate] --> G[Re-scan to verify]
    G -.-> C
```

**Key learnings**
- Always get written scope and permission first.
- Scans produce false positives; each finding must be validated.
- Reports should include: description, affected host, CVSS, evidence, fix recommendation.
- Vulnerability assessment = *finding* weaknesses; penetration testing = *exploiting* them.

**Outcome:** I can run a complete assessment cycle and write a clear findings report.

---

## Day 22 – Penetration Testing Basics: Phases

**Key learnings**
- **Reconnaissance** – passive (OSINT, whois, DNS) and active gathering.
- **Scanning & enumeration** – open ports, services, users, shares.
- **Exploitation** – using a vulnerability to gain access.
- **Post-exploitation** – privilege escalation, persistence, pivoting (simulated only in the lab).
- **Reporting** – the most valuable deliverable.
- Test types: black-box, grey-box, white-box.

![Pen Test Phases](images/pentest-phases.svg)

**Outcome:** I can describe each phase and the tools used in it.

---

## Day 23 – Ethical Hacking Guidelines

**Key learnings**
- Obtain **written authorisation** and a defined **scope / rules of engagement** before any test.
- Do no harm: avoid data loss, outages and unnecessary data access; protect any data found.
- Report all findings honestly and keep them confidential.
- Know the law: IT Act 2000 (India), CFAA (US), Computer Misuse Act (UK). Unauthorised testing is a crime.
- Certifications connected to this path: CEH, OSCP, CompTIA PenTest+.

**Outcome:** I understand the legal and ethical boundaries of ethical hacking.

---

## Day 24 – Pen Test Tools: Nmap, Metasploit, Burp Suite

**Key learnings**
- **Nmap** – scanning/enumeration; `-sV` versions, `-O` OS detection, `-sC` default scripts.
- **Metasploit** – exploit framework: modules (exploit, auxiliary, payload, post).
- **Burp Suite** – intercepting proxy for testing web applications (Proxy, Repeater, Intruder, Scanner).

**Commands practised (lab VMs only)**
```bash
nmap -sC -sV -O 192.168.56.101
msfconsole
msf6 > search vsftpd
msf6 > use exploit/unix/ftp/vsftpd_234_backdoor
msf6 > set RHOSTS 192.168.56.101
msf6 > run
```

```mermaid
flowchart LR
    B[Browser] --> P[Burp Proxy intercept] --> W[Target Web App]
    P --> R[Repeater / Intruder]
```

**Outcome:** I performed a controlled scan and exploit against a deliberately vulnerable VM.

---

## Day 25 – Incident Response Lifecycle

**Key learnings**
- An **event** is any observable occurrence; an **incident** is an event that violates security policy.
- Lifecycle phases (NIST): Preparation → Detection & Analysis → Containment, Eradication & Recovery → Post-Incident Activity.
- Quick decision: isolate affected hosts first, preserve evidence, then clean.

![IR Lifecycle](images/ir-lifecycle.svg)

**Outcome:** I can walk through an incident from detection to lessons learned.

---

## Day 26 – Building an Incident Response Plan

**Key learnings**
- Plan contents: purpose and scope, roles (IR team, legal, PR, management), severity levels, contact list, playbooks, communication plan, evidence-handling procedure, review schedule.
- Playbooks for common cases: ransomware, phishing, data breach, DDoS, lost laptop.
- Test the plan with tabletop exercises and update after every incident.

```mermaid
flowchart TD
    A[Alert raised] --> B{Severity?}
    B -- Low --> C[Handle by SOC L1]
    B -- High --> D[Activate IR team]
    D --> E[Contain] --> F[Eradicate] --> G[Recover] --> H[Report & review]
```

**Outcome:** I drafted the structure of a real IR plan.

---

## Day 27 – Malware Types

**Key learnings**
| Type | Behaviour |
|---|---|
| Virus | Attaches to files, needs user action to spread |
| Worm | Self-replicates over networks |
| Trojan | Disguised as legitimate software |
| Ransomware | Encrypts files and demands payment |
| Spyware / Keylogger | Steals data secretly |
| Rootkit | Hides deep in the OS |
| Botnet | Network of infected machines controlled remotely |

- Ransomware defence: offline backups, patching, least privilege, email filtering.

**Outcome:** I can classify malware by behaviour.

---

## Day 28 – Static & Dynamic Malware Analysis

**Key learnings**
- **Static analysis** (without running): file hash, strings, PE headers, imports, disassembly (Ghidra, IDA).
- **Dynamic analysis** (running in a sandbox/VM): behaviour, network calls, file/registry changes (Procmon, Wireshark, Cuckoo, any.run).
- Always analyse in an isolated VM with snapshots and no real network.

**Commands practised**
```bash
sha256sum sample.bin
file sample.bin
strings sample.bin | less
```

```mermaid
flowchart LR
    S[Sample] --> ST[Static: hash, strings, PE info] --> DY[Dynamic: run in sandbox] --> IOC[Extract IoCs] --> R[Report + detection rules]
```

**Outcome:** I know the safe workflow for examining a suspicious file.

---

## Day 29 – Digital Forensics: Chain of Custody & Evidence Collection

**Key learnings**
- Order of volatility: RAM → network state → running processes → disk → logs → backups.
- **Chain of custody** documents who handled evidence, when and why, so it remains admissible.
- Never work on original evidence: create a bit-by-bit image and verify with hashes (MD5/SHA-256).
- Use write-blockers for disks.

```mermaid
flowchart LR
    A[Identify] --> B[Collect & Label] --> C[Hash original] --> D[Create forensic image] --> E[Hash image = match?] --> F[Analyse copy] --> G[Report & store]
```

**Outcome:** I can explain correct evidence handling.

---

## Day 30 – Forensic Tools: FTK Imager & EnCase

**Key learnings**
- **FTK Imager** – free tool to create disk/RAM images, preview files, and verify hashes.
- **EnCase** – commercial suite for full investigation, keyword search, timeline and reporting.
- Other tools: Autopsy, Volatility (memory), Wireshark (network forensics).
- Artifacts to examine: browser history, prefetch, registry, deleted files, event logs.

**Outcome:** I understand which forensic tool fits each investigation task.

---

## Day 31 – Mobile OS Security: Android & iOS

**Key learnings**
| Feature | Android | iOS |
|---|---|---|
| Kernel | Linux-based | XNU (Darwin) |
| App model | Sandbox per app (UID) | Strict app sandbox |
| Install source | Play Store + sideloading | App Store (mostly) |
| Encryption | File-based encryption | Hardware encryption (Secure Enclave) |

- Threats: malicious apps, insecure Wi-Fi, SMS phishing, rooting/jailbreaking, outdated OS.
- Defences: updates, permission review, screen lock, remote wipe, MDM.

**Outcome:** I can compare Android and iOS security models.

---

## Day 32 – Mobile App Security Testing

**Key learnings**
- Follow the **OWASP Mobile Top 10** (insecure storage, weak authentication, insecure communication, poor cryptography, etc.).
- **Static testing:** decompile APK (apktool, jadx), review manifest and hardcoded secrets.
- **Dynamic testing:** Frida, Burp proxy, Objection; check certificate pinning and local storage.
- Tools: MobSF automates both static and dynamic analysis.

```mermaid
flowchart LR
    A[APK / IPA] --> B[Static analysis MobSF / jadx] --> C[Dynamic: run on emulator + Burp] --> D[Findings mapped to OWASP MASVS] --> E[Report]
```

**Outcome:** I know the workflow for testing a mobile app.

---

## Day 33 – IoT Security: Vulnerabilities & Challenges

**Key learnings**
- Common weaknesses: default/hardcoded passwords, unpatched firmware, open ports, unencrypted traffic, insecure APIs.
- Challenges: low-power devices, no update mechanism, huge scale, long lifespans.
- Famous example: **Mirai botnet** built from IoT cameras and routers.
- Defences: change defaults, network segmentation (separate IoT VLAN), firmware updates, disable unused services.

```mermaid
graph LR
    D[IoT Device] <--> G[Gateway] <--> C[Cloud / App]
    D -.weak: default creds, old firmware.-> X1[Risk]
    G -.weak: open ports.-> X2[Risk]
    C -.weak: insecure API.-> X3[Risk]
```

**Outcome:** I can list IoT attack surfaces and mitigations.

---

## Day 34 – IoT Penetration Testing

**Key learnings**
- Test areas: hardware (UART/JTAG), firmware, network, web/mobile interface, cloud API.
- Firmware workflow: obtain firmware → `binwalk` to extract → search for passwords, keys, outdated libraries.
- Tools: Nmap, Wireshark, Burp, binwalk, Firmwalker, Shodan (for exposure research).

**Commands practised**
```bash
binwalk -e firmware.bin
grep -ri "password" _firmware.bin.extracted/
nmap -sV -p- 192.168.56.150
```

**Outcome:** I understand the structured approach to testing an IoT device.

---

## Day 35 – Cloud Security: IaaS, PaaS, SaaS

**Key learnings**
- **IaaS** (AWS EC2, Azure VM), **PaaS** (App Engine, Heroku), **SaaS** (Gmail, Office 365).
- Deployment models: public, private, hybrid, multi-cloud.
- **Shared responsibility model:** provider secures the cloud; customer secures what they put *in* the cloud.

![Cloud Models](images/cloud-models.svg)

**Outcome:** I understand who is responsible for what in each cloud model.

---

## Day 36 – Cloud Security Best Practices: IAM & MFA

**Key learnings**
- **IAM:** least privilege, role-based access, no shared accounts, rotate keys, never use the root account.
- **MFA** on all users, especially admins.
- Encrypt data at rest and in transit; enable logging (CloudTrail / Azure Monitor); avoid public storage buckets.
- Most cloud breaches come from misconfiguration, not provider failure.

```mermaid
flowchart LR
    U[User] --> A[Username + Password] --> M[MFA code / app / key] --> P{IAM policy allows?}
    P -- yes --> R[Resource access]
    P -- no --> D[Denied + logged]
```

**Outcome:** I can apply core cloud hardening measures.

---

## Day 37 – Threat Hunting & Detection: EDR & SIEM

**Key learnings**
- **Threat hunting** = proactively searching for threats that evaded automated controls; starts with a hypothesis.
- **SIEM** (Splunk, Wazuh, ELK) collects, correlates and alerts on logs.
- **EDR** (CrowdStrike, Defender for Endpoint) monitors endpoints and allows isolation and response.
- Framework: **MITRE ATT&CK** maps adversary tactics and techniques.

```mermaid
flowchart LR
    H[Hypothesis] --> D[Collect data: SIEM / EDR logs] --> I[Investigate anomalies] --> F{Threat found?}
    F -- yes --> R[Respond & document] --> N[Create new detection rule]
    F -- no --> H
```

**Outcome:** I can describe the hunting loop and the tools involved.

---

## Day 38 – Investigating Indicators of Compromise (IoC)

**Key learnings**
- **IoC examples:** malicious IP/domain, file hash, unusual registry key, odd outbound traffic, repeated failed logins, new admin accounts.
- Pivot from one IoC to find related activity across logs.
- Enrich IoCs with VirusTotal, AbuseIPDB, AlienVault OTX.
- IoC (evidence something happened) vs IoA (indicator of attack in progress).

**Commands practised**
```bash
grep "Failed password" /var/log/auth.log | awk '{print $11}' | sort | uniq -c | sort -nr
sha256sum suspicious.exe        # search hash on VirusTotal
```

**Outcome:** I can extract IoCs from logs and verify them against threat intelligence.

---

## Day 39 – OS Hardening: Linux & Windows

**Key learnings**
| Linux | Windows |
|---|---|
| Update with `apt update && apt upgrade` | Windows Update / WSUS |
| Disable root SSH login (`PermitRootLogin no`) | Enforce strong password + lockout policy |
| Use key-based SSH, change default port | Enable BitLocker, Defender, Firewall |
| Remove unused services (`systemctl disable`) | Disable SMBv1, unused ports/services |
| Enable UFW/iptables, Fail2ban, auditd | Enable auditing, AppLocker, LAPS |

- Follow benchmarks: **CIS Benchmarks**; scan with Lynis (Linux).

```bash
sudo lynis audit system
sudo ufw enable && sudo ufw allow 22/tcp
```

**Outcome:** I hardened Linux and Windows machines using standard checklists.

---

## Day 40 – Network Security Hardening: VPNs & Firewalls

**Key learnings**
- **VPN** creates an encrypted tunnel (IPSec, OpenVPN, WireGuard); site-to-site and remote access types.
- Firewall best practices: default deny, allow only what is needed, log dropped traffic, review rules regularly.
- Segmentation with VLANs, DMZ, disable unused switch ports, change default device passwords, use SSH instead of Telnet.

```mermaid
graph LR
    U[Remote user] ==encrypted VPN tunnel==> VG[VPN Gateway] --> FW[Firewall] --> IN[Internal servers]
```

**Outcome:** I can design a basic hardened network with a VPN and firewall.

---

## Day 41 – Project Planning & Virtualisation Setup

![Lab Topology](images/lab-topology.svg)

**Work done**
- Defined lab goals, host requirements (≥16 GB RAM, 100 GB disk, virtualisation enabled in BIOS).
- Installed **VMware Workstation / VirtualBox**.
- Downloaded ISOs: Kali Linux, Ubuntu, Windows evaluation image.

**Outcome:** Hypervisor ready and ISO files prepared.

---

## Day 42 – Creating VMs & Isolated Network

**Work done**
- Created three VMs: **Kali (attacker)**, **Windows (target)**, **Linux (target/monitor)**.
- Configured a **Host-Only / Internal network** (192.168.56.0/24) so no traffic reaches the internet.
- Took a **clean snapshot** of each VM.
- Verified connectivity:
```bash
ip a
ping 192.168.56.102
```

**Outcome:** All VMs communicate with each other and are isolated from the outside.

---

## Day 43 – Installing Security Tools

**Work done**
- **Nessus Essentials** installed for vulnerability scanning.
- **Metasploit** (preinstalled on Kali) initialised: `sudo msfdb init`.
- **Wireshark** installed on the Linux VM to capture lab traffic.
- Updated all tools and plugins; took snapshots again.

**Outcome:** The lab has scanning, exploitation and traffic-analysis tools in place.

---

## Day 44 – Running Tests in the Lab

**Work done**
```mermaid
flowchart LR
    A[Nmap discovery] --> B[Nessus vulnerability scan] --> C[Metasploit exploit test] --> D[Wireshark capture & analysis] --> E[Document findings]
```
- Ran Nmap discovery and a Nessus scan on the target VMs.
- Tested one known vulnerability with Metasploit.
- Captured the attack in Wireshark and identified the packets involved.
- Recorded findings with severity (CVSS) and recommended fixes.

**Outcome:** Completed an end-to-end scan → exploit → analyse workflow in a controlled lab.

---

## Day 45 – Final Report, Revision & Conclusion

**Work done**
- Compiled the project report (objective, architecture, tools, steps, findings, remediation).
- Revised all modules: fundamentals, networking, crypto, VA/PT, IR, cloud/mobile/IoT, hardening.
- Cleaned up lab, restored snapshots.

**Overall learning summary**
- Built a solid base in security concepts, Linux and Windows internals.
- Gained hands-on experience with Nmap, Wireshark, Nessus, Metasploit and Burp Suite.
- Understood defensive work: incident response, forensics, threat hunting and hardening.
- Learned the importance of ethics, authorisation and documentation.

**Next steps:** Practise on TryHackMe / Hack The Box, learn SIEM (Splunk/Wazuh), prepare for CompTIA Security+ / CEH.

**Outcome:** 45-day training completed with a working cybersecurity lab project.
