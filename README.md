# -Task-1-FUTURE_CS_01
# demoqa.com — Passive Vulnerability Assessment

**Type:** Read-only security audit  
**Target:** [demoqa.com](https://demoqa.com) — a public demo site built for testing web automation tools  
**Date:** May 2026  
**Status:** Complete

---

## What this is

This is a passive security assessment of demoqa.com, carried out as part of a security consulting learning exercise. The goal was to look at what the site exposes by default — response headers, cookie settings, visible server information — and document anything that could cause problems for a real business running a similar setup.

No accounts were accessed. No forms were submitted with malicious input. No denial-of-service techniques were used. This is the kind of check a security consultant would do in the first hour of any engagement: read what the server volunteers, and report what stands out.

---

## Site tested

**URL:** https://demoqa.com  
**Why this site:** demoqa.com is a publicly available demo application maintained by Toolsqa for web automation testing. It is a legal and appropriate target for this kind of passive review.

---

## Tools used

| Tool | Purpose |
|------|---------|
| Browser DevTools | Response header inspection, cookie attributes, console errors |
| OWASP ZAP (passive mode) | Spider and passive scan — no active attacks |
| Nmap | Basic port scan to identify exposed services |

OWASP ZAP was run in passive mode only. The active scan was not used.

---

## Scope

**In scope:**
- Public-facing pages on demoqa.com
- HTTP response headers
- Cookie attributes
- Publicly visible server information
- Open ports on the host

**Out of scope:**
- Any authenticated or login-protected pages
- Form submission testing
- Database interaction
- API endpoints
- JavaScript dependency audits

---

## Findings summary

| ID | Finding | Risk |
|----|---------|------|
| F-01 | No Content-Security-Policy header | HIGH |
| F-02 | Site can be embedded in external frames (clickjacking) | HIGH |
| F-03 | Session cookies missing HttpOnly, Secure, SameSite flags | MEDIUM |
| F-04 | Server version disclosed in response headers | MEDIUM |
| F-05 | No Referrer-Policy header | LOW |

All five findings are server configuration issues. None require application code changes.

---

## Files in this repository

```
/
├── README.md                            — this file
├── report/
│   └── demoqa_Vulnerability_Assessment.docx   — full written report
├── presentation/
│   └── demoqa_Security_Audit.pdf        — Canva slide deck (exported)
└── evidence/
    └── notes.md                         — observation notes from each tool
```

---

## How to replicate this

If you want to run the same checks yourself:

**Headers (no tool needed):**
```bash
curl -I https://demoqa.com
```
Look at what comes back. Check for Content-Security-Policy, X-Frame-Options, Strict-Transport-Security, Referrer-Policy, X-Content-Type-Options. If they are missing, that is a finding.

**Cookies:**  
Open DevTools in Chrome or Firefox → Application tab → Cookies → demoqa.com. Check the HttpOnly, Secure, and SameSite columns for each cookie.

**Port scan:**
```bash
nmap -sV --open demoqa.com
```
Note any open ports beyond 80 and 443.

**OWASP ZAP:**  
Automated Scan → enter the URL → select Passive Scan Only. Do not run the Active Scan on a site you do not own or have written permission to test.

---

## Methodology

This assessment follows the OWASP Web Security Testing Guide (WSTG) passive reconnaissance approach. Risk ratings use a qualitative HIGH / MEDIUM / LOW scale aligned with CVSS v3.1 severity bands.

---

## About this project

Built as part of the Future Interns security consulting learning track.  
Connect on LinkedIn: [Future Interns](https://www.linkedin.com/company/future-interns)
