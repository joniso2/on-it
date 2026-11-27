<div align="center">

  <h1>🛡️ ON-IT</h1>

  <h3>Secure Operations Platform: Incident Ticketing, Workforce Tracking & Security Monitoring</h3>

  <p>
    <strong>Incident lifecycle · SLA & escalation · Role-based access control · Audit logging & security alerting</strong>
    <br />
    Built for Hebrew-speaking, mobile-first operations teams
  </p>

  <br />

  <p>
    <img src="https://img.shields.io/badge/Next.js-16-000000?style=for-the-badge&logo=next.js&logoColor=white" />
    <img src="https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black" />
    <img src="https://img.shields.io/badge/TypeScript-strict-3178C6?style=for-the-badge&logo=typescript&logoColor=white" />
    <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" />
    <img src="https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white" />
  </p>

  <p>
    <img src="https://img.shields.io/badge/status-pilot-brightgreen?style=flat-square" />
    <img src="https://img.shields.io/badge/pentest-all%20findings%20fixed-success?style=flat-square" />
    <img src="https://img.shields.io/badge/language-Hebrew%20RTL-blue?style=flat-square" />
    <img src="https://img.shields.io/badge/source-private-red?style=flat-square" />
  </p>

</div>

<br />

> **About this repository:** ON-IT's source code is private. This page gives a high-level overview of what I built: the full-stack engineering as well as the security, monitoring and incident-handling work. I'm happy to go into more depth in an interview.

---

## 👋 About Me

I'm **Yonatan Nakash**, a cybersecurity student. I designed, built and operate ON-IT end to end: the data model, the full-stack application, access-control design, deployment, security testing and remediation.

I'm looking for roles as a **SOC Analyst (Tier 1)**, **Security Analyst**, **Junior IT / Technical Security** or **Technical Support Engineer**.

<a href="https://www.linkedin.com/in/yonatan-nakash/"><img src="https://img.shields.io/badge/LinkedIn-Yonatan%20Nakash-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="mailto:joniso152468@gmail.com"><img src="https://img.shields.io/badge/Email-joniso152468%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>

---

## 🎯 Skills Demonstrated

| Area | What I did in ON-IT |
|:---|:---|
| 🚨 **Security monitoring & alerting** | Built detection for brute-force and credential-stuffing attempts, with alerts to administrators and safeguards against alert fatigue |
| 📜 **Log analysis & audit trails** | Designed a searchable audit log covering logins, failed logins, permission denials, account and role changes, and configuration changes |
| 🎫 **Incident handling** | The product is an incident workflow: triage, assignment, acknowledgment deadlines, SLA tracking, escalation and closure |
| 🔑 **Identity & access management** | Role-based access control with least privilege and data-scope isolation between teams |
| 🐞 **Vulnerability remediation** | Ran a penetration test and a security audit, then fixed and verified every finding |
| 🌐 **Web application security** | Content Security Policy, security headers, input validation, hardened cookies |
| 🔒 **Authentication & sessions** | Password hashing, hashed session tokens, session timeouts and revocation, secure password reset |
| 💻 **Full-stack development** | Built the whole application in TypeScript: a Next.js and React front end, server-side business logic and a PostgreSQL data layer |
| 🗄️ **Database design** | Relational data model, type-safe queries, and transactions for multi-step changes |
| 🧪 **Testing & CI** | Unit, integration and end-to-end test suites, with continuous integration on every pull request |
| 🛠️ **Technical support & operations** | Running the system in production: releases and rollbacks, user support, troubleshooting notification delivery |
| 📝 **Security documentation** | Security, access-control and architecture documentation maintained as project deliverables |

---

## 🎬 Screenshots

<div align="center">
<table>
  <tr>
    <td align="center">
      <strong>🏠 Admin Dashboard</strong>
      <br /><br />
      <img src="screenshots/dashboard.png" width="100%" alt="Admin Dashboard" />
    </td>
  </tr>
  <tr>
    <td align="center">
      <strong>📋 Ticket Board: filters, stats & SLA tracking</strong>
      <br /><br />
      <img src="screenshots/tickets.png" width="100%" alt="Ticket Board" />
    </td>
  </tr>
  <tr>
    <td align="center">
      <strong>👥 Attendance Management</strong>
      <br /><br />
      <img src="screenshots/attendance.png" width="100%" alt="Attendance Grid" />
    </td>
  </tr>
  <tr>
    <td align="center">
      <strong>📊 Reports Hub: PDF, Excel & CSV export</strong>
      <br /><br />
      <img src="screenshots/reports.png" width="100%" alt="Reports" />
    </td>
  </tr>
</table>
</div>

---

## 🚨 Security Monitoring: Brute-Force Detection

```mermaid
flowchart TD
    A["Login attempt"] --> B{"Layered<br/>rate limits"}
    B -- "over limit" --> C["Generic error"]
    C --> D["Security event<br/>in audit log"]
    D --> E["Alert to<br/>administrators"]
    B -- "within limit" --> F["Password check"]
    F -- "fail" --> G["Generic error<br/>+ audit event"]
    F -- "success" --> H["New session"]
```

- **Layered rate limiting** checked before any password verification
- **No username enumeration:** every failed login looks the same, whether or not the account exists
- **Event-based alerting:** one alert per threshold crossing instead of one per request, so admins aren't flooded
- **Fail closed:** if a security check can't run, the login is refused

---

## 🧯 Incident Response Example: Suspected Account Attack

| Phase | What the administrator does in ON-IT |
|:---|:---|
| **1. Detect** | Receives an in-app security alert |
| **2. Triage** | Filters the audit log by event type, user and time range to see what happened |
| **3. Contain** | Revokes the account's active sessions, resets its password, or deactivates the account |
| **4. Recover** | The user sets a new password through a secure, time-limited reset link |
| **5. Review** | Every containment action is itself recorded in the audit log |

---

## 🔐 Security Engineering (Defense in Depth)

<table>
  <tr>
    <td width="50%" valign="top">

#### 🔑 Authentication & Sessions
- Passwords hashed with bcrypt, never stored in plaintext
- Session tokens stored only as hashes
- Server-side session timeouts and revocation
- Temporary password with a forced change on first login
- Single-use, time-limited password-reset links

</td>
<td width="50%" valign="top">

#### 🎭 Authorization (Least Privilege)
- Hierarchical role-based access control with fine-grained permissions
- Permission check at the entry of every state-changing action
- Data-scope filtering enforced in the database queries
- Protection against IDOR: out-of-scope records can't be read or changed
- Refused access attempts are logged

</td>
  </tr>
  <tr>
    <td width="50%" valign="top">

#### 🌐 Web Application Hardening
- CSRF protection on every state-changing action
- Content Security Policy and standard security headers
- Hardened cookies (`HttpOnly`, `Secure`, `SameSite`)
- Schema validation on every user input

</td>
<td width="50%" valign="top">

#### 💉 Injection Defenses
- Output encoding in server-generated PDF reports
- Protection against CSV / Excel formula injection in exports
- Sanitising of user text before it is sent out in notifications

</td>
  </tr>
  <tr>
    <td width="50%" valign="top">

#### 🔗 Integration Security
- Signature validation on incoming webhooks
- Background job endpoints protected by a secret, compared in constant time
- Secrets kept only in server-side configuration

</td>
<td width="50%" valign="top">

#### 📜 Audit & Accountability
- Audit records for security-relevant and administrative actions
- Each record captures who, what, when and the change made
- Audit history is never deleted or rewritten by the app

</td>
  </tr>
</table>

---

## 🐞 Penetration Test & Security Audit

I ran a penetration test, and later a broader security audit of the system. Every finding was fixed and verified. The finding types, mapped to the OWASP Top 10 (2021):

| Finding type | OWASP category | How it was fixed |
|:---|:---|:---|
| Insecure direct object reference (IDOR) | A01 Broken Access Control | Scope checks enforced on every record lookup |
| Timing side channel in a secret comparison | A02 Cryptographic Failures | Constant-time comparison |
| Error details leaked in responses | A05 Security Misconfiguration | Generic errors to the user, details logged on the server only |
| Secret exposed in a URL | A05 Security Misconfiguration | Moved into a request header |
| Unsafe content relayed in outgoing messages | A03 Injection | Sanitising and length limits on input |
| Rate-limit bypass through spoofed headers | A07 Identification & Authentication Failures | Trusted source for the client IP |
| Webhook signature replay | A08 Software & Data Integrity Failures | Signature checked against a fixed, configured URL |

The fixes shipped in staged releases, each with pre-release checks, post-deploy smoke tests and a rollback plan.

---

## ✨ Product Features

| Module | Capabilities |
|:---|:---|
| 🎫 **Tickets** | Priority-based SLA deadlines · categories and subcategories · full lifecycle from open to closed · manual or automatic assignment based on role and availability · acknowledgment deadline · escalation · comments · event timeline |
| ⏱️ **Escalation** | Overdue tickets are escalated, and unacknowledged assignments are escalated to supervisors and managers, with safeguards against duplicate escalation |
| 👥 **Workforce attendance** | Shift check-in / check-out, daily status and availability planning, linked to automatic assignment |
| 🔔 **Notifications** | In-app, push and WhatsApp, with delivery tracking · assignment alerts to the assignee and their supervisors · reminders on open assignments |
| 📊 **Reports** | Multiple report types exported to PDF (RTL Hebrew), Excel and CSV, filtered to each viewer's access scope |
| ⚙️ **Admin & operations** | User and role management, session management, audit log viewer, runtime settings, operations dashboard |
| 📱 **PWA** | Installable mobile experience, built mobile-first and right-to-left |

---

## 💻 Software Engineering

<table>
  <tr>
    <td width="50%" valign="top">

#### 🧱 Full-Stack Application
- Next.js App Router with React Server Components and Server Actions
- TypeScript in strict mode from the database schema to the UI
- One consistent pipeline for every state-changing action
- Typed, schema-validated inputs at the server boundary

</td>
<td width="50%" valign="top">

#### 🗄️ Data & Reliability
- Relational data model in PostgreSQL with type-safe queries
- Database transactions for multi-step changes
- Scheduled escalation jobs guarded against duplicate processing
- Business rules such as SLA targets configurable at runtime

</td>
  </tr>
  <tr>
    <td width="50%" valign="top">

#### 📱 Frontend & UX
- Mobile-first, right-to-left Hebrew interface
- Responsive layouts for phone, tablet and desktop
- Installable PWA with push notifications
- Centralised UI strings and local date and time formats

</td>
<td width="50%" valign="top">

#### 🔌 Integrations & Reporting
- WhatsApp messaging with delivery status received through webhooks
- Web push, and email for password resets
- Server-side PDF rendering in right-to-left Hebrew
- Excel and CSV exports

</td>
  </tr>
</table>

---

## 🏗️ Architecture

```mermaid
flowchart TD
    U["Browser / installed PWA"] --> M["Middleware<br/>session · security headers"]
    M --> S["Server Components & Server Actions"]
    S --> P["Every change:<br/>CSRF → permission → validation<br/>→ database write → audit → notify"]
    P --> DB[("PostgreSQL")]
    S --> EXT["Notifications & report rendering"]
```

---

## 🧪 Quality & DevOps

- **Continuous integration** on every pull request: type check, lint, unit tests, integration tests and a production build
- **Automated tests:** unit, integration (against a real database) and end-to-end (Playwright)
- **Release process:** pre-release checks, deploy, smoke tests, rollback plan
- **Documentation** kept in sync with the code

---

## 🛠️ Tech Stack

| Layer | Technology |
|:---|:---|
| **Frontend** | Next.js 16 (App Router), React 19, Tailwind CSS 4, shadcn/ui |
| **Language** | TypeScript (strict) |
| **Database** | PostgreSQL, Drizzle ORM |
| **Security** | bcrypt, Content Security Policy, Zod validation, rate limiting |
| **Notifications** | WhatsApp, Web Push, email |
| **Reporting** | PDF, Excel, CSV |
| **Testing** | Vitest, Playwright, GitHub Actions |
| **Hosting** | Vercel |

---

<div align="center">

  > **🔒 The source code is private.** More detail is available in an interview.

  <br />

  **📬 Contact:** [LinkedIn](https://www.linkedin.com/in/yonatan-nakash/) · [joniso152468@gmail.com](mailto:joniso152468@gmail.com)

</div>
