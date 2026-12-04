# Cybersecurity Essentials — Study Notes

[![Read online](https://img.shields.io/badge/Read%20online-Blue%20Team%20Notes-2747c9?logo=bookstack&logoColor=white)](https://ammaryasser28.github.io/?t=essentials) ![Defensive Security](https://img.shields.io/badge/Defensive%20Security-informational) ![SOC](https://img.shields.io/badge/SOC-informational)

Structured notes for the **Cybersecurity Essentials** course of a SOC-track Cybersecurity Diploma. They cover the defensive side of security end to end: identity and access, Active Directory, network defense, input attacks and injection, vulnerability management, mobile security, data loss prevention, ransomware resilience, and the frameworks SOC teams use to describe attacks.

📖 **Read it online:** every note in this repo is on [Blue Team Notes](https://ammaryasser28.github.io/?t=essentials), with interactive diagrams, search across all four courses, and progress tracking.

> 🌐 **Language:** the notes are written in Arabic (Egyptian dialect), with every technical term and command kept in English. Each note also has a full English version: switch to **EN** at the top of [the site](https://ammaryasser28.github.io/?t=essentials&lang=en).

## Learning Path

The notes are organized like a learning path: each **module** is a folder, and its **rooms** (notes) are numbered in the order to study them, from the easiest to the hardest. Every module builds on the ones before it.

> **Before this course:** [Introduction to Cybersecurity](https://github.com/ammaryasser28/Introduction-To-Cyber-Security)  
> **After this course:** [SANS SEC450](https://github.com/ammaryasser28/SEC450)

| # | Module | What you learn | Rooms |
|---|---|---|---|
| 01 | SOC Foundations | What you protect and what normal traffic looks like, and the layered defense model | 2 |
| 02 | Security Frameworks | The shared language of a SOC: NIST CSF, the Cyber Kill Chain, the Unified Kill Chain, MITRE ATT&CK and the Pyramid of Pain | 5 |
| 03 | Network Security Architecture | Securing the infrastructure, ending in a full secure-network case study and the DNS sinkhole with its bypasses | 7 |
| 04 | Zero Trust & Access Management | Who gets access to what: Zero Trust, IAM and access control models | 3 |
| 05 | Active Directory & Privileged Access | Identity inside the enterprise: from local accounts to Active Directory, Group Policy and PAM | 4 |
| 06 | Password Security & Authentication | How passwords are stored and cracked: hashing, salting and peppering, cracking techniques, Windows hashes and SSH keys | 4 |
| 07 | Log Analysis & Digital Forensics | The analyst's daily work: core log types, network and authentication logs, impossible travel, and forensics | 4 |
| 08 | Web Communication & Sessions | HTTP and sessions through a defender's eyes | 2 |
| 09 | Web Attacks & Injection | From untrusted input to injection, XSS, buffer overflows, the OWASP Top 10 and the WAF | 8 |
| 10 | Vulnerability Management & Security Testing | From scanning and risk scoring to pentesting, red and purple teams, and the Log4Shell case study | 4 |
| 11 | Data Loss Prevention & Exfiltration | Data loss, DLP operations and SIEM integration, exfiltration and DNS tunneling | 4 |
| 12 | Ransomware & Backup Resilience | Ransomware and the LockBit case study, redundancy and RAID, and backup strategy | 4 |
| 13 | Cloud & Mobile Security | Beyond the data center: virtualization and cloud security, mobile threats, rooting and jailbreaking, and MDM | 4 |

## Contents (55 notes)

### Module 01 — SOC Foundations

1. [Asset Awareness & Traffic Flow](01%20-%20SOC%20Foundations/01%20-%20Asset%20Awareness%20%26%20Traffic%20Flow.md)
2. [Defense in Depth Model](01%20-%20SOC%20Foundations/02%20-%20Defense%20in%20Depth%20Model.md)

### Module 02 — Security Frameworks

1. [NIST Cybersecurity Framework (CSF)](02%20-%20Security%20Frameworks/01%20-%20NIST%20Cybersecurity%20Framework%20%28CSF%29.md)
2. [Cyber Kill Chain](02%20-%20Security%20Frameworks/02%20-%20Cyber%20Kill%20Chain.md)
3. [Unified Kill Chain](02%20-%20Security%20Frameworks/03%20-%20Unified%20Kill%20Chain.md)
4. [MITRE ATT&CK Framework](02%20-%20Security%20Frameworks/04%20-%20MITRE%20ATT%26CK%20Framework.md)
5. [Pyramid of Pain](02%20-%20Security%20Frameworks/05%20-%20Pyramid%20of%20Pain.md)

### Module 03 — Network Security Architecture

1. [Router & Switch Attacks](03%20-%20Network%20Security%20Architecture/01%20-%20Router%20%26%20Switch%20Attacks.md)
2. [VLANs, Protocols & Secure Topology Design](03%20-%20Network%20Security%20Architecture/02%20-%20VLANs%2C%20Protocols%20%26%20Secure%20Topology%20Design.md)
3. [Firewalls & Network Placement](03%20-%20Network%20Security%20Architecture/03%20-%20Firewalls%20%26%20Network%20Placement.md)
4. [Proxies & Load Balancers](03%20-%20Network%20Security%20Architecture/04%20-%20Proxies%20%26%20Load%20Balancers.md)
5. [Network Access Control & Honeypots](03%20-%20Network%20Security%20Architecture/05%20-%20Network%20Access%20Control%20%26%20Honeypots.md)
6. [Secure Network Design — Case Study](03%20-%20Network%20Security%20Architecture/06%20-%20Secure%20Network%20Design%20%E2%80%94%20Case%20Study.md)
7. [DNS Sinkhole — How It Works & How It Can Be Bypassed](03%20-%20Network%20Security%20Architecture/07%20-%20DNS%20Sinkhole%20%E2%80%94%20How%20It%20Works%20%26%20How%20It%20Can%20Be%20Bypassed.md)

### Module 04 — Zero Trust & Access Management

1. [Zero Trust Model](04%20-%20Zero%20Trust%20%26%20Access%20Management/01%20-%20Zero%20Trust%20Model.md)
2. [Identity & Access Management (IAM)](04%20-%20Zero%20Trust%20%26%20Access%20Management/02%20-%20Identity%20%26%20Access%20Management%20%28IAM%29.md)
3. [Access Control Models](04%20-%20Zero%20Trust%20%26%20Access%20Management/03%20-%20Access%20Control%20Models.md)

### Module 05 — Active Directory & Privileged Access

1. [Local Identity & the Scaling Problem](05%20-%20Active%20Directory%20%26%20Privileged%20Access/01%20-%20Local%20Identity%20%26%20the%20Scaling%20Problem.md)
2. [Active Directory Core Concepts](05%20-%20Active%20Directory%20%26%20Privileged%20Access/02%20-%20Active%20Directory%20Core%20Concepts.md)
3. [Group Policy & Credential Storage](05%20-%20Active%20Directory%20%26%20Privileged%20Access/03%20-%20Group%20Policy%20%26%20Credential%20Storage.md)
4. [Privileged Access Management (PAM)](05%20-%20Active%20Directory%20%26%20Privileged%20Access/04%20-%20Privileged%20Access%20Management%20%28PAM%29.md)

### Module 06 — Password Security & Authentication

1. [Password Hashing, Salting & Peppering](06%20-%20Password%20Security%20%26%20Authentication/01%20-%20Password%20Hashing%2C%20Salting%20%26%20Peppering.md)
2. [Password Cracking Techniques](06%20-%20Password%20Security%20%26%20Authentication/02%20-%20Password%20Cracking%20Techniques.md)
3. [Windows Authentication Hashes — LM, NTLM & NTLMv2](06%20-%20Password%20Security%20%26%20Authentication/03%20-%20Windows%20Authentication%20Hashes%20%E2%80%94%20LM%2C%20NTLM%20%26%20NTLMv2.md)
4. [SSH Key Authentication & Privilege Escalation](06%20-%20Password%20Security%20%26%20Authentication/04%20-%20SSH%20Key%20Authentication%20%26%20Privilege%20Escalation.md)

### Module 07 — Log Analysis & Digital Forensics

1. [Core Log Types & Web Server Logs](07%20-%20Log%20Analysis%20%26%20Digital%20Forensics/01%20-%20Core%20Log%20Types%20%26%20Web%20Server%20Logs.md)
2. [Network & Authentication Logs](07%20-%20Log%20Analysis%20%26%20Digital%20Forensics/02%20-%20Network%20%26%20Authentication%20Logs.md)
3. [Impossible Travel & VPN Detection](07%20-%20Log%20Analysis%20%26%20Digital%20Forensics/03%20-%20Impossible%20Travel%20%26%20VPN%20Detection.md)
4. [Deleted Data, Forensics & Secure Deletion](07%20-%20Log%20Analysis%20%26%20Digital%20Forensics/04%20-%20Deleted%20Data%2C%20Forensics%20%26%20Secure%20Deletion.md)

### Module 08 — Web Communication & Sessions

1. [HTTP Requests, Responses & Headers](08%20-%20Web%20Communication%20%26%20Sessions/01%20-%20HTTP%20Requests%2C%20Responses%20%26%20Headers.md)
2. [Cookies & Session Security](08%20-%20Web%20Communication%20%26%20Sessions/02%20-%20Cookies%20%26%20Session%20Security.md)

### Module 09 — Web Attacks & Injection

1. [Input Attacks Fundamentals](09%20-%20Web%20Attacks%20%26%20Injection/01%20-%20Input%20Attacks%20Fundamentals.md)
2. [SQL Injection Basics & In-Band Attacks](09%20-%20Web%20Attacks%20%26%20Injection/02%20-%20SQL%20Injection%20Basics%20%26%20In-Band%20Attacks.md)
3. [Blind & Advanced SQL Injection with Defences](09%20-%20Web%20Attacks%20%26%20Injection/03%20-%20Blind%20%26%20Advanced%20SQL%20Injection%20with%20Defences.md)
4. [Cross-Site Scripting (XSS)](09%20-%20Web%20Attacks%20%26%20Injection/04%20-%20Cross-Site%20Scripting%20%28XSS%29.md)
5. [OS Command Injection](09%20-%20Web%20Attacks%20%26%20Injection/05%20-%20OS%20Command%20Injection.md)
6. [Buffer Overflow](09%20-%20Web%20Attacks%20%26%20Injection/06%20-%20Buffer%20Overflow.md)
7. [OWASP Top 10](09%20-%20Web%20Attacks%20%26%20Injection/07%20-%20OWASP%20Top%2010.md)
8. [WAF (Web Application Firewall)](09%20-%20Web%20Attacks%20%26%20Injection/08%20-%20WAF%20%28Web%20Application%20Firewall%29.md)

### Module 10 — Vulnerability Management & Security Testing

1. [Vulnerability Assessment & Risk Scoring](10%20-%20Vulnerability%20Management%20%26%20Security%20Testing/01%20-%20Vulnerability%20Assessment%20%26%20Risk%20Scoring.md)
2. [Penetration Testing, Red Teaming & Purple Teaming](10%20-%20Vulnerability%20Management%20%26%20Security%20Testing/02%20-%20Penetration%20Testing%2C%20Red%20Teaming%20%26%20Purple%20Teaming.md)
3. [Pentest Types, Phases & Attack Surface Management](10%20-%20Vulnerability%20Management%20%26%20Security%20Testing/03%20-%20Pentest%20Types%2C%20Phases%20%26%20Attack%20Surface%20Management.md)
4. [Log4Shell Case Study (CVE-2021-44228)](10%20-%20Vulnerability%20Management%20%26%20Security%20Testing/04%20-%20Log4Shell%20Case%20Study%20%28CVE-2021-44228%29.md)

### Module 11 — Data Loss Prevention & Exfiltration

1. [Data Loss Fundamentals & DLP Operations](11%20-%20Data%20Loss%20Prevention%20%26%20Exfiltration/01%20-%20Data%20Loss%20Fundamentals%20%26%20DLP%20Operations.md)
2. [DLP Tools & SIEM Integration](11%20-%20Data%20Loss%20Prevention%20%26%20Exfiltration/02%20-%20DLP%20Tools%20%26%20SIEM%20Integration.md)
3. [Data Exfiltration & DNS Tunneling](11%20-%20Data%20Loss%20Prevention%20%26%20Exfiltration/03%20-%20Data%20Exfiltration%20%26%20DNS%20Tunneling.md)
4. [Interview Questions Review — Data Loss & Exfiltration](11%20-%20Data%20Loss%20Prevention%20%26%20Exfiltration/04%20-%20Interview%20Questions%20Review%20%E2%80%94%20Data%20Loss%20%26%20Exfiltration.md)

### Module 12 — Ransomware & Backup Resilience

1. [Ransomware & the LockBit Case Study](12%20-%20Ransomware%20%26%20Backup%20Resilience/01%20-%20Ransomware%20%26%20the%20LockBit%20Case%20Study.md)
2. [Redundancy, High Availability & RAID](12%20-%20Ransomware%20%26%20Backup%20Resilience/02%20-%20Redundancy%2C%20High%20Availability%20%26%20RAID.md)
3. [Backup Strategies & Data Recovery](12%20-%20Ransomware%20%26%20Backup%20Resilience/03%20-%20Backup%20Strategies%20%26%20Data%20Recovery.md)
4. [Interview Questions Review — Ransomware & Backup Resilience](12%20-%20Ransomware%20%26%20Backup%20Resilience/04%20-%20Interview%20Questions%20Review%20%E2%80%94%20Ransomware%20%26%20Backup%20Resilience.md)

### Module 13 — Cloud & Mobile Security

1. [Virtualization & Cloud Security](13%20-%20Cloud%20%26%20Mobile%20Security/01%20-%20Virtualization%20%26%20Cloud%20Security.md)
2. [Mobile Threats & Platform Security](13%20-%20Cloud%20%26%20Mobile%20Security/02%20-%20Mobile%20Threats%20%26%20Platform%20Security.md)
3. [Jailbreaking, Rooting & Mobile Malware](13%20-%20Cloud%20%26%20Mobile%20Security/03%20-%20Jailbreaking%2C%20Rooting%20%26%20Mobile%20Malware.md)
4. [Mobile Device Management (MDM)](13%20-%20Cloud%20%26%20Mobile%20Security/04%20-%20Mobile%20Device%20Management%20%28MDM%29.md)

---

**Author:** Bn Yasser — Cybersecurity Instructor  
[LinkedIn](https://www.linkedin.com/in/bn-yasser/) · [GitHub](https://github.com/ammaryasser28)

⭐ If these notes help you, consider giving the repo a star.
