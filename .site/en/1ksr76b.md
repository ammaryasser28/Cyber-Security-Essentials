| Topic | Level | Reading Time | Prerequisites |
|---|---|---|---|
| HTTP Requests, Responses, and Headers | Beginner | ~25 min | Core Log Types and Web Server Logs |

> **The goal of this section:**  
> You'll understand how the web works from the connection to the response, why HTTP is stateless, the main methods and which of them are dangerous when access control is weak, the most important request headers and security headers, and how to read status codes as a SOC analyst and turn their patterns into security meaning.


## Learning Objectives

By the end of this section, you will be able to:

- Explain why web application security matters and why a SOC analyst must understand how the web works.
- Walk through the three steps of web communication: **connect**, **request**, **response**.
- Explain that **HTTP is stateless** and what **virtual hosting** adds.
- Compare the HTTP methods **GET**, **POST**, **PUT**, **PATCH**, **DELETE**, **HEAD**, and **OPTIONS**, with their security implications.
- Describe the important **request headers** and the **response security headers**.
- Read the five **status code classes** and the specific 4xx and 5xx codes.
- Map **patterns of status codes** in logs to likely attacks.

## Table of Contents

- [Learning Objectives](#learning-objectives)
- [Why Web Application Security Matters](#why-web-application-security-matters)
- [How Web Communication Works](#how-web-communication-works)
  - [Three Steps](#three-steps)
  - [HTTP Is Stateless](#http-is-stateless)
  - [Virtual Hosting](#virtual-hosting)
- [HTTP Request Methods](#http-request-methods)
  - [GET and POST](#get-and-post)
  - [PUT, PATCH, and DELETE](#put-patch-and-delete)
  - [HEAD and OPTIONS](#head-and-options)
  - [A SOC Tip: Know What Is Normal](#a-soc-tip-know-what-is-normal)
- [Important HTTP Request Headers](#important-http-request-headers)
- [Response Security Headers](#response-security-headers)
- [Responses and Status Code Classes](#responses-and-status-code-classes)
  - [Response Structure](#response-structure)
  - [4xx Client Errors](#4xx-client-errors)
  - [5xx Server Errors](#5xx-server-errors)
  - [What Patterns Mean to a SOC Analyst](#what-patterns-mean-to-a-soc-analyst)
- [Career Path Connections](#career-path-connections)
- [Key Terms Glossary](#key-terms-glossary)
- [Summary](#summary)

## Why Web Application Security Matters

This is one of **the most important topics to understand well.** **Before you secure something, you have to understand how it works and where its weak points are.**

As a **SOC analyst** you'll be monitoring web attacks, so you need a strong understanding of the technology you're monitoring.

Web applications are **exposed to the internet 24 hours a day and handle sensitive data** (credentials, payments, and personal information), and they are **the most frequently attacked layer.**

```mermaid
flowchart LR
    A["Web applications"] --> B["Exposed to the internet around the clock"]
    A --> C["Handle credentials, payments, personal information"]
    A --> D["The most frequently attacked layer"]
    B --> E["SOC analysts must understand the technology they monitor"]
    C --> E
    D --> E
```

## How Web Communication Works

### Three Steps

| # | Step | What Happens |
|---|---|---|
| 1 | **Connect** | A TCP connection to the server: **port 80 for HTTP, port 443 for HTTPS** |
| 2 | **Request** | The client sends `GET /help/index.html HTTP/1.1` along with headers (Host, User-Agent, and Cookie) |
| 3 | **Response** | The server returns a status line, HTTP headers, and the HTML content (the body) |

```mermaid
flowchart LR
    A["1. Connect: TCP, port 80 or 443"] --> B["2. Request: GET /help/index.html HTTP/1.1 plus headers"]
    B --> C["3. Response: status line, headers, body"]
```

### HTTP Is Stateless

Every request is **independent**, and the server **doesn't remember previous requests.** Without an extra mechanism such as **cookies**, the server **can't tell that two requests come from the same user.** Websites have to **remember logged-in users, shopping carts, and sessions.**

### Virtual Hosting

**A single web server with a single IP can host many domains.** The **Host header** says which site is being requested.

> [!NOTE]
> Statelessness is the reason cookies and sessions exist, covered in Cookies and Session Security, and the Host header is the same mechanism that makes a direct-IP bypass unreliable, as explained in the DNS Sinkhole file. Both come straight from the three-step model above.

## HTTP Request Methods

> [!TIP]
> The basic difference between GET and POST and the most common status codes were explained in [How Browsers Talk to Servers](https://ammaryasser28.github.io/?t=intro&n=05%20-%20How%20the%20Web%20%26%20Email%20Work%2F02%20-%20How%20Browsers%20Talk%20to%20Servers.md&lang=en). Here we continue with all the methods and headers through a defender's eyes.

### GET and POST

| Method | Purpose | Detail |
|---|---|---|
| **GET** | Retrieve data | Used to open a page and fetch images and API data. **The parameters are visible in the URL**, so they get saved in **browser history, proxy logs, and server logs**, and they're easy for an attacker to modify. **Never send passwords or tokens in GET parameters** |
| **POST** | Send data to the server | Login forms and uploads. **The data is in the body, not the URL**, which suits sensitive data, **but it is not a security control** |

```text
GET /account?id=123 HTTP/1.1
Host: example.com
```

```text
POST /login HTTP/1.1
Host: example.com
Content-Type: application/x-www-form-urlencoded

username=admin&password=1234
```

> [!IMPORTANT]
> Security note: POST bodies are where SQL injection and command injection payloads are commonly sent. Moving data from the URL to the body hides it from browser history and many logs, but it does nothing to make the data safe, because the attacker controls the body just as much as the URL.

### PUT, PATCH, and DELETE

| Method | Purpose |
|---|---|
| **PUT** | **Creates or fully replaces a resource.** If user 10 exists and we want to update all of their information, `/api/users/10` is the resource being replaced |
| **PATCH** | **Updates part** of a resource. **PUT replaces everything, PATCH changes only the fields you send** |
| **DELETE** | **Deletes a resource**, for example `DELETE /users/10`. **Very dangerous if access control is weak** |

```text
PUT /api/users/10 HTTP/1.1
Host: example.com
Content-Type: application/json

{"name": "Ahmed Hassan",
 "email": "ahmed@example.com",
 "role": "analyst"}
```

### HEAD and OPTIONS

| Method | Purpose |
|---|---|
| **HEAD** | Like GET, but it **returns only the headers, without the body.** Used to check whether a resource exists and to inspect metadata |
| **OPTIONS** | **Asks the server which methods are allowed.** The response looks like `Allow: GET, POST, PUT` |

```mermaid
flowchart TD
    A["HTTP methods"] --> B["GET: retrieve, parameters visible in URL"]
    A --> C["POST: send data in the body"]
    A --> D["PUT: create or fully replace"]
    A --> E["PATCH: update part of a resource"]
    A --> F["DELETE: remove, dangerous with weak access control"]
    A --> G["HEAD: headers only"]
    A --> H["OPTIONS: which methods are allowed"]
```

### A SOC Tip: Know What Is Normal

**Understand the anatomy of your organization's website** and monitor the normal requests and expected behavior. **Build detection use cases for anomalous activity.**

**Example:** if the site **doesn't let users update their information online and requires an office visit instead**, monitoring **PUT requests** helps you detect abnormal behavior.

> [!TIP]
> This is the same baselining idea from Asset Awareness and Traffic Flow, applied at the HTTP-method level. A method the site never legitimately uses is a near-perfect detection rule: any PUT or DELETE against a read-only site is worth looking at, with almost no false positives.

## Important HTTP Request Headers

| Header | Meaning |
|---|---|
| **Host** | The target domain. With virtual hosting, **it decides which site on the server** |
| **User-Agent** | The client software. **Often spoofed, and attack tools have well-known values** |
| **Cookie** | **Session identifiers**, sent automatically with every request to the site |
| **Authorization** | **Credentials or tokens** (Bearer and Basic) that authenticate the request |
| **Referer and Origin** | **Where the request came from.** Used in CSRF checks |
| **Content-Type and Content-Length** | **The format and size** of the request body |
| **X-Forwarded-For** | **The client's original IP** behind proxies and load balancers. **It can be forged, so don't trust it blindly** |

```mermaid
flowchart LR
    A["Request headers"] --> B["Host: which site"]
    A --> C["User-Agent: client software, often spoofed"]
    A --> D["Cookie: session identifiers"]
    A --> E["Authorization: credentials or tokens"]
    A --> F["Referer and Origin: where it came from"]
    A --> G["Content-Type and Content-Length: body format and size"]
    A --> H["X-Forwarded-For: original client IP, can be forged"]
```

> [!WARNING]
> Every header is attacker-controlled input. User-Agent and X-Forwarded-For can be forged freely, and they flow into logs and databases, which is why they appear as injection points throughout the Web Attacks & Injection module. X-Forwarded-For is also how the real client IP is recovered behind a load balancer, as covered in Proxies and Load Balancers, so it must be trusted only when it is set by your own infrastructure.

## Response Security Headers

| Header | What It Does |
|---|---|
| **Strict-Transport-Security (HSTS)** | **Forces browsers to use HTTPS** and defeats SSL stripping |
| **Content-Security-Policy** | **Sets which sources scripts can be loaded from** (against XSS) |
| **X-Content-Type-Options: nosniff** | **Stops the browser from guessing (sniffing) the content type** |
| **X-Frame-Options / frame-ancestors** | **Stops the page from being framed by other sites** (clickjacking) |
| **Set-Cookie** | Sets cookies **and their security flags** (`HttpOnly`, Secure, and SameSite) |

**Why it matters:** **missing security headers are one of the most common findings under Security Misconfiguration.**

```mermaid
flowchart TD
    A["Response security headers"] --> B["HSTS: force HTTPS, defeats SSL stripping"]
    A --> C["CSP: limit script sources, anti-XSS"]
    A --> D["nosniff: stop content-type guessing"]
    A --> E["X-Frame-Options / frame-ancestors: stop clickjacking"]
    A --> F["Set-Cookie: HttpOnly, Secure, SameSite flags"]
```

> [!NOTE]
> Each header here is the delivery mechanism for a defence covered elsewhere: CSP is one of the XSS damage limiters in Cross-Site Scripting (XSS), the cookie flags are covered in Cookies and Session Security, and HSTS is covered with the attacks on TLS in TLS & HTTPS Handshake (Introduction). Missing headers are an easy-to-check, easy-to-fix finding, which is why they appear so often in assessments.

## Responses and Status Code Classes

### Response Structure

```text
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 1024

<html>...</html>
```

After receiving the request, the server returns a response made up of a **status code, headers, and a body.**

| Class | Meaning | Examples |
|---|---|---|
| **1xx** | Informational | Rarely used |
| **2xx** | Success | `200 OK`, `201 Created`, `204 No Content` (success with no body) |
| **3xx** | Redirection | `301 Moved Permanently`, `302 Found` (temporary), `304 Not Modified` |
| **4xx** | Client errors | **The request is the problem** |
| **5xx** | Server errors | **The server is the problem** |

### 4xx Client Errors

| Code | Meaning |
|---|---|
| **400 Bad Request** | The server **can't process the request** because it's malformed or invalid |
| **401 Unauthorized** | **Authentication is required**, but the user didn't provide valid credentials |
| **403 Forbidden** | The server **understands the request**, but the user **doesn't have permission** to access the resource |
| **404 Not Found** | The requested resource **doesn't exist** |
| **405 Method Not Allowed** | The resource exists, but it **doesn't accept this HTTP method** |
| **429 Too Many Requests** | **Rate limiting**: the client sent too many requests in a given time |

**401 versus 403:** 401 means **authentication is missing or invalid.** 403 means **the request was understood, but access isn't allowed.**

### 5xx Server Errors

| Code | Meaning |
|---|---|
| **500 Internal Server Error** | An error happened and the server **can't say what it was**: an application code error or a database failure |
| **502 Bad Gateway** | A gateway or proxy **received an invalid response from an upstream server** |
| **503 Service Unavailable** | **Temporarily unable to process requests**: overload, maintenance, or resource exhaustion. It may send `Retry-After: 120` |

```mermaid
flowchart TD
    A["Status code classes"] --> B["2xx: success"]
    A --> C["3xx: redirection"]
    A --> D["4xx: the request is the problem: 400, 401, 403, 404, 405, 429"]
    A --> E["5xx: the server is the problem: 500, 502, 503"]
```

### What Patterns Mean to a SOC Analyst

| Pattern in the Logs | What It May Mean |
|---|---|
| **Frequent 500 errors** | **Injection or fuzzing**: unexpected input was sent to break the application |
| **Many 401 / 403** | **Brute force, credential stuffing, or access-control probing** |
| **Many 404 from one IP** | **Directory and file scanning** (forced browsing) |
| **Many 405** | Someone **testing which methods are allowed** |
| **Spike of 503** | A possible **DoS or DDoS** |
| **A 200 on a suspicious request** | **The dangerous one:** **the attack may have succeeded** |

```mermaid
flowchart LR
    A["Many 404 from one IP"] --> B["Directory scanning"]
    C["Many 401/403"] --> D["Brute force, credential stuffing, access-control probing"]
    E["Frequent 500"] --> F["Injection or fuzzing"]
    G["Many 405"] --> H["Testing allowed methods"]
    I["503 spike"] --> J["Possible DoS or DDoS"]
    K["200 on a suspicious request"] --> L["The attack may have worked"]
```

> [!IMPORTANT]
> The last row is the most important one to remember. Errors mean an attack was blocked or failed; a 200 on a request that looks malicious means the application accepted it. This is the same attempt-versus-success reasoning applied to the SQL injection and brute-force examples in Core Log Types and Web Server Logs, where a 200 with an unusual response size was the warning sign.

## Career Path Connections

| Career Path | How This Topic Applies |
|---|---|
| SOC Analyst | Builds detection use cases from normal method and status-code patterns, and reads status-code patterns as attack indicators |
| Penetration Tester | Enumerates allowed methods with OPTIONS, tests weak access control on PUT and DELETE, and checks for missing security headers |
| GRC | Security headers and HTTPS enforcement are common, easy-to-audit web application requirements |
| Cloud Security | API gateways and CDNs set many of these headers, so verifying them at the edge is part of cloud web hardening |

## Key Terms Glossary

| Term | Definition |
|---|---|
| HTTP | The protocol used to request and deliver web content |
| Stateless | A property where each request is independent and the server remembers nothing between requests |
| Virtual Hosting | One web server and IP address hosting many domains, distinguished by the Host header |
| GET / POST | Methods to retrieve data and to send data in the request body |
| PUT / PATCH / DELETE | Methods to replace, partially update, and remove a resource |
| HEAD / OPTIONS | Methods returning only headers, and listing which methods are allowed |
| Referer / Origin | Headers showing where a request came from, used in CSRF checks |
| HSTS | HTTP Strict Transport Security, forcing browsers to use HTTPS |
| Clickjacking | Tricking a user into clicking something by framing a page inside another site |
| Status Code | A three-digit code in a response indicating the result of the request |
| Forced Browsing | Requesting many guessed paths to find hidden files and directories |
| Credential Stuffing | Trying leaked username and password pairs against other sites |

## Summary

- **Web applications are the most attacked layer:** exposed 24 hours a day and handling sensitive data.
- **Web communication has three steps:** connect, request, and response.
- **HTTP is stateless:** which is why cookies and sessions exist.
- **Methods have different security implications:** GET shows parameters in the URL, POST puts them in the body (not a security control), and DELETE is dangerous when access control is weak.
- **Know your site's normal methods:** a PUT on a read-only site is an excellent detection use case.
- **Headers are attacker-controlled input:** User-Agent and X-Forwarded-For can be forged.
- **Response security headers deliver defences:** HSTS, CSP, nosniff, frame protection, and cookie flags.
- **Status codes classify as 1xx to 5xx:** and 401 versus 403 is an important difference.
- **Patterns map to attacks:** 500 = injection/fuzzing, 401/403 = brute force, 404 = scanning, 405 = testing methods, 503 = DoS, and a 200 on a suspicious request = the attack may have succeeded.
