| Topic | Level | Reading Time | Prerequisites |
|---|---|---|---|
| Cookies and Session Security | Beginner | ~15 min | HTTP Requests, Responses, and Headers |

> **The goal of this section:**  
> You'll understand why cookies were created in the first place (because HTTP doesn't remember anything), how a session is built step by step with Set-Cookie and Cookie, what each security attribute means, the difference between persistent and session cookies, the four attacks on sessions (hijacking, fixation, CSRF, and tampering), and the best practices for protecting a session.

## Learning Objectives

By the end of this section, you will be able to:

- Explain why cookies exist and why putting state in the **URL** is insecure.
- Walk through the five-step **session workflow** using `Set-Cookie` and `Cookie`.
- Describe each cookie attribute: **HttpOnly**, **Secure**, **SameSite**, **Domain and Path**, and **Expires / Max-Age**.
- Compare **persistent** and **non-persistent (session)** cookies and the security implication of each.
- Describe four attacks: **session hijacking**, **session fixation**, **CSRF**, and **cookie tampering**.
- Apply the six best practices for protecting sessions.

## Table of Contents

- [Learning Objectives](#learning-objectives)
- [Why Cookies Exist](#why-cookies-exist)
  - [The Early Solution: State in the URL](#the-early-solution-state-in-the-url)
  - [The Better Solution: Cookies](#the-better-solution-cookies)
- [How Cookies Work](#how-cookies-work)
  - [The Session Workflow](#the-session-workflow)
  - [Cookie Attributes](#cookie-attributes)
- [Persistent Versus Non-Persistent Cookies](#persistent-versus-non-persistent-cookies)
- [Attacks on Cookies and Sessions](#attacks-on-cookies-and-sessions)
  - [Session Hijacking and Cookie Theft](#session-hijacking-and-cookie-theft)
  - [Session Fixation](#session-fixation)
  - [CSRF](#csrf)
  - [Cookie Tampering](#cookie-tampering)
- [Protecting Sessions: Best Practices](#protecting-sessions-best-practices)
- [Career Path Connections](#career-path-connections)
- [Key Terms Glossary](#key-terms-glossary)
- [Summary](#summary)

## Why Cookies Exist

**HTTP is stateless**, so the server **can't automatically link** several requests to the same user. But sessions **need state**: a shopping cart, for example, needs the server to **remember the items that were added earlier.**

### The Early Solution: State in the URL

```text
http://www.sample[.]org/shopping/cart.cgi?acctno=182727338363&itemno1=12877&itemno2=92762
```

**Insecure:** the account number and the items are **visible and editable**, **saved in logs and history**, and **easy to share by accident.**

### The Better Solution: Cookies

A **cookie** is **a small piece of data stored in the browser** and set by the server **to track the user and maintain state between requests.** The browser **stores cookies per domain**, and **sends each cookie only to the same site that set it.**

```mermaid
flowchart LR
    A["State in the URL: visible, editable, logged, easy to share by accident"] --> B["Insecure"]
    C["Cookie: small data stored in the browser, set by the server"] --> D["Sent back only to the site that set it"]
```

> [!NOTE]
> Statelessness, covered in HTTP Requests, Responses, and Headers, is the root cause: the protocol has no memory, so every login system has to build one. The cookie is that memory, which is exactly why it becomes the target.

## How Cookies Work

### The Session Workflow

| # | Step |
|---|---|
| 1 | The client sends a **login request** |
| 2 | The server responds with a cookie in the response: `Set-Cookie: session_id=abc123xyz; HttpOnly; Secure` |
| 3 | The browser **stores the cookie** for this site |
| 4 | **Every later request to the same site includes it automatically**: `Cookie: session_id=abc123xyz` |
| 5 | The server **recognizes the user from the session ID** |

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: 1. Login request
    S-->>C: 2. Set-Cookie with session_id=abc123xyz, HttpOnly, Secure
    Note over C: 3. Browser stores the cookie for this site
    C->>S: 4. Every later request includes Cookie: session_id=abc123xyz
    Note over S: 5. Server recognizes the user from the session ID
```

### Cookie Attributes

| Attribute | What It Does |
|---|---|
| **HttpOnly** | **JavaScript can't read the cookie** (limits theft through XSS) |
| **Secure** | **Sent only over HTTPS** |
| **SameSite** (Strict, Lax, and None) | **Controls cross-site sending** (limits CSRF) |
| **Domain and Path** | Which sites and paths **receive** the cookie |
| **Expires / Max-Age** | **When it gets deleted**, which is what **makes it persistent** |

```mermaid
flowchart TD
    A["Set-Cookie attributes"] --> B["HttpOnly: JavaScript cannot read it, limits XSS theft"]
    A --> C["Secure: sent only over HTTPS"]
    A --> D["SameSite: controls cross-site sending, limits CSRF"]
    A --> E["Domain and Path: which sites and paths receive it"]
    A --> F["Expires / Max-Age: when it is deleted, makes it persistent"]
```

> [!TIP]
> A one-line way to remember the three security flags: HttpOnly protects the cookie from scripts, Secure protects it on the wire, and SameSite protects it from being sent by other sites. Each one maps to a different attack in the sections below.

## Persistent Versus Non-Persistent Cookies

| | Persistent Cookies | Non-Persistent (Session) Cookies |
|---|---|---|
| **Storage** | On the **hard drive** | In **memory** |
| **Survives browser close and reboot?** | **Yes** | **No** |
| **Duration** | A long period (days to years) | A short period |
| **Used for** | Tracking user activity and "remember me" | Temporary login sessions |
| **Concern** | **Privacy concerns** | May require re-authentication, because the user's information isn't remembered |

**Security implication:** **a stolen persistent cookie gives the attacker access for a long period.** Sensitive applications should use **short lifetimes, server-side session expiry, and re-authentication for critical actions.**

```mermaid
flowchart LR
    A["Stolen persistent cookie"] --> B["Attacker access for days to years"]
    C["Stolen session cookie"] --> D["Access ends when the session or browser closes"]
```

## Attacks on Cookies and Sessions

### Session Hijacking and Cookie Theft

An attacker who **obtains the session ID** **sends requests with that cookie and impersonates the victim, without a password.** It gets stolen through **XSS, sniffing over HTTP, malware, and shared computers.**

### Session Fixation

The attacker **makes the victim use a session ID the attacker already knows**, then **waits for the login.** **The fix:** **issue a new session ID at login.**

### CSRF

**(Cross-Site Request Forgery)**: browsers **attach cookies automatically**, so **a malicious site** can **make the victim's browser send a request to the target site.** **Defences:** SameSite cookies, anti-CSRF tokens, and Origin checks.

### Cookie Tampering

Editing cookie values (`role=user` to `role=admin`) **succeeds when the server trusts client-side data.**

| Attack | Mechanism | Main Defence |
|---|---|---|
| **Session hijacking** | Stealing a session ID and using it | HttpOnly, Secure, and a shorter lifetime |
| **Session fixation** | Forcing the victim onto a session ID the attacker knows | A new session ID at login |
| **CSRF** | A malicious site abuses the fact that the browser sends cookies automatically | SameSite, anti-CSRF tokens, and Origin checks |
| **Cookie tampering** | Editing cookie values | **Don't trust client data; keep the state on the server** |

```mermaid
flowchart TD
    A["Attacks on sessions"] --> B["Hijacking: steal the session ID via XSS, sniffing over HTTP, malware, shared computers"]
    A --> C["Fixation: victim uses an ID the attacker already knows"]
    A --> D["CSRF: browser attaches cookies automatically to a forged request"]
    A --> E["Tampering: edit cookie values the server trusts"]
```

> [!IMPORTANT]
> Session hijacking is the identity-side consequence of XSS. A script that reads the session cookie, as described in Cross-Site Scripting (XSS), gives the attacker the user's login without the password or the MFA. When that stolen session is replayed from another country, it is what the Impossible Travel and VPN Detection file teaches you to spot, and revoking sessions and tokens is the first containment step there.

> [!WARNING]
> CSRF works because of a feature, not a bug: the browser attaches cookies automatically to every request to a site, including requests triggered by a different site. That is why the SameSite attribute exists, and why reading anti-CSRF tokens is one of the things an XSS attacker aims for, since XSS defeats token-based CSRF protection.

## Protecting Sessions: Best Practices

| # | Practice | Detail |
|---|---|---|
| 1 | **Cookie flags** | Set **HttpOnly, Secure, and SameSite** on every session cookie |
| 2 | **Random IDs** | Use **long, random** session IDs that can't be guessed |
| 3 | **Regenerate at login** | Issue a **new session ID** at login, which stops session fixation |
| 4 | **Short timeouts** | **End idle sessions quickly** and require re-authentication for critical actions |
| 5 | **Invalidate on logout** | **Destroy the session on the server**, not just in the browser |
| 6 | **No sensitive data** | **Never store passwords or personal data in cookies** |

**Remember:** **whoever holds the session ID is treated as the user**, so it has to be **protected like a password.**

```mermaid
flowchart LR
    A["Flags: HttpOnly, Secure, SameSite"] --> G["Protected session"]
    B["Long random IDs"] --> G
    C["New ID at login"] --> G
    D["Short idle timeouts"] --> G
    E["Server-side destroy on logout"] --> G
    F["No sensitive data in cookies"] --> G
```

> [!TIP]
> Practices 5 and 6 are the ones most often forgotten. Deleting the cookie in the browser on logout does nothing if the server still accepts that ID, and a cookie holding role or price data is cookie tampering waiting to happen. Keep the state on the server and let the cookie be only a random reference to it.

## Career Path Connections

| Career Path | How This Topic Applies |
|---|---|
| SOC Analyst | Treats a session or refresh token used from a new location or device as likely token theft, and revokes sessions during containment |
| Penetration Tester | Checks cookie flags, session ID randomness, fixation at login, logout invalidation, and CSRF protection |
| GRC | Session timeout and cookie security settings are common, auditable web application controls |
| Cloud Security | Cloud identity providers issue session and refresh tokens, so token lifetime and revocation are core cloud security settings |

## Key Terms Glossary

| Term | Definition |
|---|---|
| Cookie | A small piece of data stored in the browser and set by the server to maintain state |
| Session ID | A value identifying a user's session, sent in a cookie with each request |
| HttpOnly | A cookie attribute preventing JavaScript from reading the cookie |
| Secure | A cookie attribute restricting the cookie to HTTPS |
| SameSite | A cookie attribute controlling whether the cookie is sent on cross-site requests |
| Persistent Cookie | A cookie stored on disk that survives closing the browser |
| Session Cookie | A cookie held in memory that disappears when the browser closes |
| Session Hijacking | Using a stolen session ID to impersonate a user |
| Session Fixation | Forcing a victim to use a session ID the attacker already knows |
| CSRF | Cross-Site Request Forgery, making a victim's browser send an unwanted request using their cookies |
| Cookie Tampering | Editing cookie values the server trusts |

## Summary

- **Cookies exist because HTTP is stateless:** and state in the URL is insecure.
- **The session workflow has five steps:** login, Set-Cookie, storage in the browser, Cookie with every request, and the server recognizing the session ID.
- **Five attributes control cookie behavior:** HttpOnly, Secure, SameSite, Domain/Path, and Expires/Max-Age.
- **Persistent cookies trade convenience for risk:** a single theft gives access for a long period.
- **Four attacks target sessions:** hijacking, fixation, CSRF, and tampering.
- **Hijacking is the identity-side result of XSS or sniffing.**
- **Six practices protect sessions:** flags, random IDs, a new ID at login, short timeouts, server-side destroy, and no sensitive data.
- **Whoever holds the session ID is treated as the user:** so it has to be protected like a password.
