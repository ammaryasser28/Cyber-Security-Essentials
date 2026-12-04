| Topic | Level | Reading Time | Prerequisites |
|---|---|---|---|
| OWASP Top 10 | Intermediate | ~30 min | Input Attacks Fundamentals, HTTP Requests, Responses, and Headers |

> **The goal of this section:**  
> You'll understand what the OWASP Top 10 list is and why it's considered the common language between developers, pentesters, and the SOC. You'll go through the 10 risks one by one (what it is, examples, defence, and a key point), learn what changed in the 2025 edition, and at the end you'll find an "attack, cause, defence" table and a SOC analyst watch-list that tie together everything explained in the input-attacks and web-fundamentals categories.



## Learning Objectives

By the end of this section, you will be able to:

- Explain what the **OWASP Top 10** is, who publishes it, and how it is used as a common language.
- Describe each of the ten risks of the **2021 edition**: what it is, examples, prevention, and its key point.
- Explain why **hiding a button is not access control** and why **authentication is not authorization**.
- Explain **SSRF** and why a cloud metadata service makes it dangerous.
- Summarize what changed in the **2025 edition**, and why numbering should be checked against the official site.
- Map each OWASP category to the files in this series that cover it.
- Use the **attack, cause, and defence** table and the SOC watch-list to connect everything.

## Table of Contents

- [Learning Objectives](#learning-objectives)
- [What Is the OWASP Top 10](#what-is-the-owasp-top-10)
- [A01: Broken Access Control](#a01-broken-access-control)
- [A02: Cryptographic Failures](#a02-cryptographic-failures)
- [A03: Injection](#a03-injection)
- [A04: Insecure Design](#a04-insecure-design)
- [A05: Security Misconfiguration](#a05-security-misconfiguration)
- [A06: Vulnerable and Outdated Components](#a06-vulnerable-and-outdated-components)
- [A07: Identification and Authentication Failures](#a07-identification-and-authentication-failures)
- [A08: Software and Data Integrity Failures](#a08-software-and-data-integrity-failures)
- [A09: Security Logging and Monitoring Failures](#a09-security-logging-and-monitoring-failures)
- [A10: Server-Side Request Forgery (SSRF)](#a10-server-side-request-forgery-ssrf)
- [What Changed in the 2025 Edition](#what-changed-in-the-2025-edition)
- [Mapping OWASP to This Series](#mapping-owasp-to-this-series)
- [How the Attacks Connect](#how-the-attacks-connect)
  - [Attack, Cause, and Defence at a Glance](#attack-cause-and-defence-at-a-glance)
  - [What a SOC Analyst Should Watch For](#what-a-soc-analyst-should-watch-for)
  - [Seven Key Points to Remember](#seven-key-points-to-remember)
- [Career Path Connections](#career-path-connections)
- [Key Terms Glossary](#key-terms-glossary)
- [Summary](#summary)

## What Is the OWASP Top 10

**OWASP (Open Worldwide Application Security Project)** is a **nonprofit community** that publishes **free security resources.**

The **Top 10** is an **awareness document** that ranks **the most critical web application risks**, based on **real vulnerability data and community surveys**, and it is updated **every few years.**

It is the **common language** between **developers, testers, and SOC analysts**, and a **baseline** for secure coding and compliance.

The list shown here is the most widely taught **2021 edition**, with the 2025 update at the end.

| ID | Risk |
|---|---|
| A01 | Broken Access Control |
| A02 | Cryptographic Failures |
| A03 | Injection |
| A04 | Insecure Design |
| A05 | Security Misconfiguration |
| A06 | Vulnerable and Outdated Components |
| A07 | Identification and Authentication Failures |
| A08 | Software and Data Integrity Failures |
| A09 | Security Logging and Monitoring Failures |
| A10 | Server-Side Request Forgery (SSRF) |

```mermaid
flowchart TD
    A["OWASP Top 10"] --> B["Access and identity: A01, A07"]
    A --> C["Data protection: A02"]
    A --> D["Code and input: A03, A10"]
    A --> E["Design and configuration: A04, A05"]
    A --> F["Software supply and integrity: A06, A08"]
    A --> G["Detection: A09"]
```

> [!NOTE]
> The grouping in the diagram is a study aid and is not part of the official list. It is a useful way to remember the ten items, and it shows that detection (A09) is a risk category of its own, which is what makes the SOC's work possible.

## A01: Broken Access Control

| What It Is | Examples | Prevention |
|---|---|---|
| Users **act outside their intended permissions.** The server **doesn't enforce who can see or do what.** **The most common serious web flaw** | **IDOR:** changing `/account?id=1001` to `id=1002` shows another user's data. **Privilege escalation:** a regular user opens `/admin` directly. Tampering with a role cookie or hidden field, and missing checks on API methods | **Deny by default.** Server-side checks **on every request, not just in the UI.** Check object ownership. RBAC and logging of access failures |

**Key point:** **Hiding a button is not access control.** **Authentication proves who you are; authorization decides what you're allowed to do.**

> [!NOTE]
> This is the same authentication-versus-authorization split from Identity and Access Management and the role and attribute models from Access Control Models. IDOR is also why a sequence of incrementing IDs in a log, covered in the SOC watch-list below, is such a clear signal.

## A02: Cryptographic Failures

| What It Is | Examples | Prevention |
|---|---|---|
| Sensitive data **isn't protected properly**, in transit or at rest, because encryption is **missing, weak, or misused.** It used to be called **"Sensitive Data Exposure"** | Login over plain HTTP. Passwords stored in plaintext or with **MD5 or SHA-1 without a salt.** Hard-coded keys, weak ciphers, old TLS versions, and predictable random numbers | **TLS 1.2 or 1.3 everywhere, with HSTS.** Hash passwords with **bcrypt, scrypt, or Argon2.** Strong algorithms such as **AES-256.** Secure key management, **and don't store data you don't need** |

**Key point:** **Never invent your own cryptography.** Use well-reviewed libraries and standards.

> [!NOTE]
> Both main preventions were covered in depth earlier: TLS & HTTPS Handshake (Introduction) for transit, and Password Hashing, Salting, and Peppering for stored passwords. The LM and NTLM hashes in Windows Authentication Hashes are a historical case of exactly this failure: weak, unsalted hashing.

## A03: Injection

| What It Is | Examples | Prevention |
|---|---|---|
| **Untrusted input is sent to an interpreter as part of a command or query**, and the interpreter **executes the attacker's data as code.** In the 2021 edition, this category **includes XSS** | **SQL injection:** `' OR '1'='1`. **OS command injection:** `; cat /etc/passwd`. **XSS**, as well as LDAP, NoSQL, and XPath injection | **Parameterized queries and safe APIs.** Server-side validation with allow-lists. **Context-aware output encoding.** Least-privilege database accounts. Avoid shell calls with user data |

**Key point:** **The root cause is always mixing code with data.** Keep them separate.

> [!NOTE]
> This single OWASP entry is the subject of an entire category in this series: Input Attacks Fundamentals, OS Command Injection, SQL Injection Basics and In-Band Attacks, Blind and Advanced SQL Injection with Defences, and Cross-Site Scripting (XSS). Buffer overflow, though a memory-level cousin, is covered in Buffer Overflow.

## A04: Insecure Design

| What It Is | Examples | Prevention |
|---|---|---|
| Flaws in the **architecture or business logic, not in the code.** **A perfect implementation of a bad design is still exposed**, because the controls weren't designed in from the start | A password reset based on easy security questions. **No rate limit** on login or coupon codes, which allows brute force and abuse. A booking flow that lets a user reserve unlimited seats without paying | **Threat modeling early.** Secure design patterns and reference architectures. Define **abuse cases alongside use cases.** Limit resource consumption per user and test the business logic |

**Key point:** Security has to be **"shifted left"**, planned **before the first line of code.**

```mermaid
flowchart LR
    A["Design: threat modeling, abuse cases"] --> B["Code"]
    B --> C["Test"]
    C --> D["Deploy"]
    E["Shift left: security planned at the first stage"] -.-> A
```

## A05: Security Misconfiguration

| What It Is | Examples | Prevention |
|---|---|---|
| Systems, frameworks, cloud services, or servers **configured insecurely or left on dangerous defaults.** **One of the easiest weaknesses for an attacker to find** | **Default admin passwords** never changed. Detailed error messages and stack traces shown to users. Directory listing enabled, **open cloud storage buckets**, unnecessary ports and services, and missing security headers | **A repeatable hardening process and secure baselines.** Remove extra features and sample apps. Change the defaults. Generic error messages. Add security headers. Review cloud permissions and scan configurations regularly |

**Key point:** Secure configuration has to be **automated and identical across development, test, and production.**

> [!NOTE]
> The missing security headers named here are the response headers listed in HTTP Requests, Responses, and Headers, and verbose error messages are the information leak that makes error-based SQL injection possible in SQL Injection Basics and In-Band Attacks. Default and exposed systems are also what Attack Surface Management is designed to find, as covered in Pentest Types, Phases, and Attack Surface Management.

## A06: Vulnerable and Outdated Components

| What It Is | Examples | Prevention |
|---|---|---|
| The application uses **libraries, frameworks, plugins, or servers with known vulnerabilities**, or that are **no longer supported.** The attacker **only needs a public exploit** | **Log4Shell (Log4j)** allowed RCE through a logging library. The **Equifax** breach came from an unpatched **Apache Struts**. Old CMS plugins and abandoned packages | **Keep an inventory of components (SBOM).** Scan dependencies for known CVEs. Patch on a schedule. Remove unused dependencies. Use only trusted, maintained sources |

**Key point:** **You can't patch something you don't know you're running.** Track every dependency.

> [!NOTE]
> The full case study is Log4Shell Case Study, and the inventory and scoring side is Vulnerability Assessment and Risk Scoring, where the CISA KEV catalog helps decide which outdated component to fix first.

## A07: Identification and Authentication Failures

| What It Is | Examples | Prevention |
|---|---|---|
| Weaknesses in **confirming the user's identity** or in managing logins and sessions let attackers **take over accounts or impersonate identities** | **Credential stuffing and brute force with no lockout.** Weak or default passwords, and no MFA. **Session IDs in the URL**, or not changed after login, or not invalidated on logout | **Multi-factor authentication.** Check passwords against breach lists. **Rate limiting and lockouts.** Secure session management with **new IDs at login.** Generic login error messages |

**Key point:** **Cookie and session** practices apply directly here.

> [!NOTE]
> The session part of this item is Cookies and Session Security, MFA and its fatigue attack are in Identity and Access Management and Mobile Threats and Platform Security, and credential guessing is covered in Password Cracking Techniques.

## A08: Software and Data Integrity Failures

| What It Is | Examples | Prevention |
|---|---|---|
| Code and data **are trusted without verifying their integrity.** Attackers **tamper with updates, libraries, or serialized data** and the application accepts them | **Supply chain attack:** a malicious update, such as **SolarWinds.** **Insecure deserialization** of untrusted objects, which can lead to code execution. Scripts loaded from a CDN with no integrity check, and unsigned auto-updates | **Digital signatures and checksums.** **Subresource Integrity (SRI)** for external scripts. **Don't deserialize untrusted data.** Secure the **CI/CD pipeline** and review code changes |

**Key point:** **"Trust, but verify."** Every piece of software or data you import must be verified.

> [!NOTE]
> SolarWinds is also cited in Privileged Access Management as the case where attackers escalated into privileged accounts, which shows how one incident can sit in two categories: a supply chain compromise to get in, and privilege escalation to go further.

## A09: Security Logging and Monitoring Failures

| What It Is | Examples | Prevention |
|---|---|---|
| Attacks **go unnoticed** because events **aren't logged, the logs aren't monitored, or nobody is alerted.** Breaches **stay hidden for months** | **Failed logins and access-control failures aren't logged.** Logs exist **only on the local server**, so the attacker can delete them. **No alerts** on repeated errors, scanning, or unusual traffic | Log **logins, failures, and high-value actions** with enough context. **Ship logs to a central SIEM.** Set up alerts and an incident response plan. **Protect log integrity and never log secrets** |

**Key point:** **This is the category that makes the SOC analyst's job possible.** Without logs there is no detection and no forensics.

> [!IMPORTANT]
> This is the category the entire Log Analysis and Digital Forensics category exists to support. Notice the two prevention items most often missed: shipping logs off the server so an attacker cannot delete them, and never logging secrets, since a log that contains passwords or tokens becomes a target of its own.

## A10: Server-Side Request Forgery (SSRF)

| What It Is | Examples | Prevention |
|---|---|---|
| The application **fetches a URL the user entered without validating it.** The attacker **makes the server send requests to places the attacker can't reach directly** | An **"import image from URL"** feature pointed at `http://localhost/admin` or an internal IP. Reaching the **cloud metadata service (`169.254.169.254`)** to steal credentials, as in the **Capital One** breach | **Allow-list the permitted domains and schemes.** Block private and loopback addresses. Disable redirects. **Segment the network and use egress firewalls.** Don't return raw responses to the user |

**Key point:** The server **acts as the attacker's proxy, inside the trusted network.**

```mermaid
flowchart LR
    A["Attacker supplies a URL"] --> B["Application fetches it without validation"]
    B --> C["Internal admin page, internal IP, or cloud metadata service"]
    C --> D["Credentials or internal data returned"]
    E["Defence: allow-list, block private addresses, egress firewall, segmentation"] -.-> B
```

> [!NOTE]
> The egress-firewall defence is the same control recommended against direct-IP bypasses in the DNS Sinkhole file and against out-of-band SQL injection in Blind and Advanced SQL Injection with Defences. Restricting what a server can reach outward is one of the few controls that helps against several unrelated attack classes at once.

## What Changed in the 2025 Edition

| Change | Detail |
|---|---|
| **Broken Access Control stays #1** | And it now **absorbs SSRF**, so SSRF **is no longer a separate category** |
| **Security Misconfiguration is #2** | **It moved up from fifth place** as cloud and configuration problems grew |
| **New: Software Supply Chain Failures** | **Widens Vulnerable Components** to cover dependencies, build systems, and distribution |
| **New: Mishandling of Exceptional Conditions** | **Poor error handling**, such as failing open or leaking details when something fails |

```mermaid
flowchart TD
    A["2021 edition"] --> B["2025 edition"]
    B --> C["A01 stays first and absorbs SSRF"]
    B --> D["Security Misconfiguration moves up to second"]
    B --> E["New: Software Supply Chain Failures widens components"]
    B --> F["New: Mishandling of Exceptional Conditions"]
```

> [!WARNING]
> Check the official OWASP site (owasp.org/Top10) for the exact numbering and wording. Details can change between releases, and an interview or audit may use either edition, so know the 2021 list and the 2025 differences. The A01 to A10 numbering in this file follows the 2021 edition.

## Mapping OWASP to This Series

| OWASP Risk | Where It Is Covered |
|---|---|
| A01 Broken Access Control | Access Control Models, Identity and Access Management, HTTP Requests, Responses, and Headers |
| A02 Cryptographic Failures | TLS & HTTPS Handshake (Introduction), Password Hashing, Salting, and Peppering, Windows Authentication Hashes |
| A03 Injection | Input Attacks Fundamentals, OS Command Injection, SQL Injection Basics and In-Band Attacks, Blind and Advanced SQL Injection with Defences, Cross-Site Scripting (XSS) |
| A04 Insecure Design | Defense in Depth Model, Zero Trust Model |
| A05 Security Misconfiguration | HTTP Requests, Responses, and Headers, Pentest Types, Phases, and Attack Surface Management |
| A06 Vulnerable and Outdated Components | Log4Shell Case Study, Vulnerability Assessment and Risk Scoring |
| A07 Identification and Authentication Failures | Cookies and Session Security, Identity and Access Management, Password Cracking Techniques |
| A08 Software and Data Integrity Failures | Privileged Access Management (SolarWinds), Log4Shell Case Study (SBOM) |
| A09 Security Logging and Monitoring Failures | Core Log Types and Web Server Logs, Network and Authentication Logs, DLP Tools and SIEM Integration |
| A10 SSRF | DNS Sinkhole (egress filtering), VLANs, Protocols, and Secure Topology Design (segmentation) |

## How the Attacks Connect

### Attack, Cause, and Defence at a Glance

| Attack | Root Cause | Main Defence |
|---|---|---|
| **OS command injection** | User input reaches a system shell | Avoid shell calls, use safe APIs, allow-list the input |
| **Buffer overflow** | Writing past the buffer's bounds | Bounds checking, memory-safe languages, ASLR, stack canaries, DEP |
| **SQL injection** | Input is pasted into queries | Parameterized queries, least privilege, validation |
| **XSS** | Untrusted input is rendered as a script | Output encoding, CSP, HttpOnly cookies, sanitization |
| **Session hijacking, CSRF** | Session cookies are stolen or sent automatically | Cookie flags, SameSite, anti-CSRF tokens, session regeneration |
| **Sniffing, MITM** | Traffic is sent without encryption | TLS 1.2 or 1.3, valid certificates, HSTS |
| **Broken access control** | Missing server-side permission checks | Deny by default, check ownership on every request |

### What a SOC Analyst Should Watch For

| Category | Signs |
|---|---|
| **Injection signs** | Quote marks, `UNION SELECT`, `SLEEP()`, semicolons, pipes, and script tags in URLs, parameters, and POST bodies. **Spikes in 500 errors** |
| **Access and login signs** | **Requests for sequential IDs**, lots of **401s and 403s**, repeated failed logins, and **a session used from two locations** |
| **Transport and config signs** | Logins over plain HTTP, certificate warnings, old TLS versions, exposed admin pages, and detailed errors |
| **Response basics** | **Correlate the logs in the SIEM**, check the HTTP method, status code, and user agent, block the source, **preserve the evidence**, and fix the root cause |

**Remember:** **a single request is rarely proof.** Look for **patterns across time, source, and target.**

```mermaid
flowchart LR
    A["Single request"] --> B["Rarely proof"]
    C["Pattern across time, source, and target"] --> D["Evidence worth acting on"]
    D --> E["Correlate in the SIEM, check method, status, user agent"]
    E --> F["Block the source, preserve evidence, patch the root cause"]
```

### Seven Key Points to Remember

| # | Point |
|---|---|
| 1 | **Never trust user input.** Validate on the server and treat all input as hostile |
| 2 | **Injection happens when data gets mixed with code.** Parameterize, encode, and separate |
| 3 | **Buffer overflow corrupts memory.** Use bounds checks, safe languages, and OS protections |
| 4 | **XSS runs the attacker's script in the victim's browser.** Encode the output and use CSP and HttpOnly |
| 5 | **HTTP is stateless.** Cookies carry the sessions, so protect them with flags, rotation, and timeouts |
| 6 | **TLS provides encryption, integrity, and authentication.** Use TLS 1.2 or 1.3 everywhere |
| 7 | **The OWASP Top 10 is your checklist**, and logging and monitoring let you detect what slips through |

> [!IMPORTANT]
> Defense in depth: no single control is enough. Layer prevention, detection, and response. Every row in the attack table has a primary defence, but the SOC watch-list exists because some attacks will get through, which is the same principle behind the layered model in Defense in Depth Model.

## Career Path Connections

| Career Path | How This Topic Applies |
|---|---|
| SOC Analyst | Uses the ten categories and the watch-list as a mental checklist when classifying web alerts, and relies on A09 for the logs to exist at all |
| Penetration Tester | Structures web assessments around the Top 10, and reports findings using its categories so clients can map them to standards |
| GRC | Cites the Top 10 as a secure-coding baseline in policies, and checks compliance requirements that reference it |
| Cloud Security | A05, A08, and A10 map strongly to cloud risks: misconfigured storage, supply chain, and metadata-service abuse through SSRF |

## Key Terms Glossary

| Term | Definition |
|---|---|
| OWASP | Open Worldwide Application Security Project, a nonprofit publishing free security resources |
| OWASP Top 10 | An awareness document ranking the most critical web application security risks |
| IDOR | Insecure Direct Object Reference, accessing another user's data by changing an identifier |
| Deny by Default | An access policy where anything not explicitly allowed is refused |
| Shift Left | Moving security planning to the earliest stage of development |
| Threat Modeling | Systematically identifying threats to a design before building it |
| Abuse Case | A scenario describing how a feature could be misused, written beside use cases |
| SBOM | Software Bill of Materials, an inventory of the components inside software |
| Insecure Deserialization | Rebuilding objects from untrusted data, which can lead to code execution |
| SRI | Subresource Integrity, a check that an external script has not been altered |
| SSRF | Server-Side Request Forgery, making a server send requests on the attacker's behalf |
| Cloud Metadata Service | A cloud-internal endpoint, at `169.254.169.254`, that provides instance information and credentials |

## Summary

- **The OWASP Top 10 is an awareness document and a common language:** it's built on real data and updated every few years.
- **A01 Broken Access Control is the most common serious flaw:** hiding a button is not access control, and authentication is not authorization.
- **A02 Cryptographic Failures means weak or missing protection:** TLS 1.2/1.3, bcrypt/scrypt/Argon2, and never invent your own cryptography.
- **A03 Injection always mixes code and data:** parameterize, encode, and separate.
- **A04 Insecure Design is a flaw in the plan, not the code:** threat modeling and abuse cases, and shift left.
- **A05 Security Misconfiguration is easy for attackers to find:** automate the hardening and keep it identical across every environment.
- **A06 Vulnerable Components needs an inventory:** an SBOM and CVE scanning, because you can't patch something you don't know you're running.
- **A07 Authentication Failures covers logins and sessions:** MFA, lockouts, and a new ID at login.
- **A08 Integrity Failures means trusting without verifying:** signatures, SRI, and securing the CI/CD pipeline.
- **A09 Logging Failures makes detection impossible:** a central SIEM, protected logs, and never logging secrets.
- **A10 SSRF turns the server into the attacker's proxy:** an allow-list, an egress firewall, and segmentation.
- **The 2025 edition merges SSRF into A01, moves Misconfiguration to second, and adds Supply Chain and Exceptional Conditions:** and confirm the numbering at owasp.org/Top10.
- **One request is rarely proof:** look for patterns across time, source, and target.
