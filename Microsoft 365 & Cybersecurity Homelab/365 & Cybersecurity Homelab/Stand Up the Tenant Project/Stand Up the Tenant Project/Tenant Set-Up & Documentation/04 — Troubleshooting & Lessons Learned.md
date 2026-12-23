## Set-Up of MFA troubleshooting
- While setting up MFA I had multiple issues arise from various interruptions (power outage, browser crash, not completing the process all the way through the first time) 

---
title: DNS Configuration and Troubleshooting - brianramirez.xyz
date: 2026-12-22
category: DNS & Domain Management
project: Microsoft 365 Business Homelab
status: In Progress
priority: High
environment: Microsoft 365 Business
tags:
  - Microsoft365
  - ExchangeOnline
  - MicrosoftEntraID
  - Cloudflare
  - DNS
  - Namecheap
  - IAM
  - Cybersecurity
  - EmailSecurity
  - Troubleshooting
  - SPF
  - MX
  - DMARC
---

# DNS Configuration and Troubleshooting - brianramirez.xyz

## 1. Project Overview

### Objective

Configure the custom domain `brianramirez.xyz` within my
existing Microsoft 365 Business tenant to support daily
personal email and professional correspondence.

The domain will be used for:

- Daily personal email
- Résumés and job applications
- Professional networking
- Recruiter and hiring manager correspondence
- Microsoft 365 administration practice
- Exchange Online administration
- Email security and authentication

### Existing Environment

| Component | Provider |
|---|---|
| Domain Registrar | Namecheap |
| DNS Hosting | Cloudflare |
| Email Hosting | Microsoft Exchange Online |
| Identity Provider | Microsoft Entra ID |
| Tenant Management | Microsoft 365 Admin Center |
| Technical Documentation | Obsidian |

---

## 2. Domain Architecture

### Primary Personal and Professional Domain

Domain: `brianramirez.xyz`

Planned email addresses:

- `***********@brianramirez.xyz`
- `****************@brianramirez.xyz`

### Secondary Domain

Domain: `brianraul.xyz`

Purpose:

- Technical homelab infrastructure
- Identity and access management practice
- Future IT and cybersecurity projects
- Potential business infrastructure

### Administrative Account Separation

Administrative accounts will remain separate from
daily-use email accounts.

- Dedicated Global Administrator account
- Emergency access (break-glass) account
- Standard licensed user account

Administrative accounts should not be used for
routine email correspondence.

---

## 3. Initial Configuration

### Microsoft 365 Domain Setup

1. Sign in to the Microsoft 365 Admin Center.
2. Navigate to Settings > Domains.
3. Add the custom domain.
4. Verify domain ownership.
5. Select Exchange and Exchange Online Protection.
6. Configure the required DNS records.
7. Return to Microsoft 365 to verify DNS configuration.

### DNS Management Decision

Maintain DNS hosting through Cloudflare rather than
transferring DNS management to Microsoft.

Benefits:

- Centralized DNS management
- Greater infrastructure flexibility
- Continued control over domain records
- Support for future websites and services
- Hands-on DNS administration experience
- No unnecessary nameserver migration

---

## 4. DNS Infrastructure

### Authoritative Nameservers

- `******.****.******.com`
- `*************.*****.com`

Microsoft 365 identified these nameservers during
the DNS verification process.

This confirms that Microsoft was querying Cloudflare
for the domain's DNS records.

### Infrastructure Flow

Namecheap (Domain Registrar)
        |
        v
Cloudflare (Authoritative DNS)
        |
        v
Microsoft 365 (Exchange Online)
        |
        v
Personal and Professional Email

---

## 5. Required Microsoft 365 DNS Records

### MX Record

Purpose:
Routes incoming email to Microsoft Exchange Online.

| Property    | Value |
| ----------- | ----- |
| Type        | MX    |
| Name        |       |
| Destination |       |
| Priority    |       |
| TTL         | Auto  |

### SPF Record

Purpose:
Authorizes Microsoft 365 to send email on behalf
of the domain.

| Property | Value |
| -------- | ----- |
| Type     | TXT   |
| Name     |       |
| TTL      |       |

Value:

`v=spf1 include:spf.protection.outlook.com -all`

### Autodiscover Record

Purpose:
Allows compatible email clients to automatically
discover Exchange Online mailbox settings.

| Property     | Value                    |
| ------------ | ------------------------ |
| Type         | CNAME                    |
| Name         | autodiscover             |
| Target       | autodiscover.outlook.com |
| Proxy Status | DNS Only                 |
| TTL          | 1 hour                   |

---

## 6. Troubleshooting Incident

### Incident Date

December 22, 2026

### Incident Title

Microsoft 365 Exchange Online DNS Verification Failure

### Problem

Microsoft 365 failed to detect the expected DNS
records for `brianramirez.xyz`.

### Error Message

"We didn't detect that you added new records to
brianramirez.xyz."

Microsoft advised verifying the DNS records and
allowing time for changes to propagate.

### Affected Service

Microsoft 365 Exchange Online domain configuration.

### Initial Symptoms

- Microsoft 365 DNS verification failed.
- Exchange Online setup could not be completed.
- Multiple MX records were present.
- Multiple SPF policies were present.

### Initial Investigation

Reviewed the DNS records configured in Cloudflare
and compared them with the records requested by
Microsoft 365.

---

## 7. Identified DNS Conflicts

### Issue #1 — Multiple MX Records

The domain contained Microsoft Exchange Online
and Namecheap email forwarding MX records.

#### Microsoft 365 MX Record

`brianramirez-xyz.mail.protection.outlook.com`

Priority: 0

#### Namecheap MX Records

- `eforward1.registrar-servers.com` — Priority 10
- `eforward2.registrar-servers.com` — Priority 10
- `eforward3.registrar-servers.com` — Priority 10
- `eforward4.registrar-servers.com` — Priority 15
- `eforward5.registrar-servers.com` — Priority 20

### Analysis

The domain contained two different email routing
services.

Although the Microsoft MX record had the highest
preference (lowest priority number), the remaining
Namecheap records could act as alternative delivery
destinations.

This configuration was unnecessary for an
Exchange Online-only email environment.

### Recommended Resolution

Remove the five Namecheap email forwarding MX
records if Namecheap forwarding is not in use.

Retain the Microsoft 365 MX record.

---

### Issue #2 — Duplicate SPF Records

Two separate SPF policies were configured.

#### Microsoft 365 SPF

`v=spf1 include:spf.protection.outlook.com -all`

#### Namecheap SPF

`v=spf1 include:spf.efwd.registrar-servers.com ~all`

### Analysis

A domain must not publish multiple SPF policies
at the same DNS name.

Multiple SPF policies can result in an SPF
PermError and negatively affect email authentication.

### Recommended Resolution

Remove the Namecheap SPF record if Namecheap
email forwarding is not being used.

Retain the Microsoft 365 SPF record.

If additional authorized email services are
introduced later, review and consolidate the SPF
policy rather than creating another SPF record.

---

## 8. DNS Records to Preserve

### Website A Record

| Property | Value |
|---|---|
| Type | A |
| Name | @ |
| Address | 162.255.119.37 |
| Proxy | Proxied |

Action: Leave unchanged during email troubleshooting.

### Website WWW Record

| Property | Value |
|---|---|
| Type | CNAME |
| Name | www |
| Target | parkingpage.namecheap.com |
| Proxy | Proxied |

Action: Leave unchanged during email troubleshooting.

### DMARC Record

| Property | Value |
|---|---|
| Type | TXT |
| Name | _dmarc |
| Proxy | DNS Only |

Current value:

`v=DMARC1; p=none; rua=mailto:ce26486d93334f45a9f7ec63323f18d9@dmarc-reports.cloudflare.net`

Action: Retain for initial monitoring.

### DMARC Policy Explanation

- `v=DMARC1` — Specifies the DMARC version.
- `p=none` — Requests monitoring without enforcement.
- `rua` — Specifies the aggregate reporting destination.

Future improvement:
Review authentication results before moving
toward quarantine or reject enforcement.

---

## 9. Remediation Procedure

### Step 1 — Access Cloudflare

Navigate to:

Cloudflare Dashboard > brianramirez.xyz > DNS > Records

### Step 2 — Remove Legacy MX Records

Remove the five Namecheap email forwarding
MX records after confirming the forwarding
service is not required.

### Step 3 — Remove Duplicate SPF

Remove:

`v=spf1 include:spf.efwd.registrar-servers.com ~all`

Retain:

`v=spf1 include:spf.protection.outlook.com -all`

### Step 4 — Verify Autodiscover

Confirm:

- Type: CNAME
- Name: autodiscover
- Target: autodiscover.outlook.com
- Proxy: DNS Only

### Step 5 — Verify Microsoft MX

Confirm:

- Type: MX
- Name: @
- Destination: brianramirez-xyz.mail.protection.outlook.com
- Priority: 0

### Step 6 — Retry Microsoft 365 Verification

Navigate to:

Microsoft 365 Admin Center > Settings > Domains

Select:

`brianramirez.xyz`

Return to the DNS configuration wizard and
retry verification.

### Step 7 — Allow DNS Propagation

Allow time for DNS changes to become visible.

If verification continues to fail:

- Confirm authoritative nameservers.
- Compare DNS values with Microsoft requirements.
- Check for duplicate SPF records.
- Check for unexpected MX records.
- Verify record names and destinations.
- Allow additional time for DNS caching.
- Confirm the domain is verified in Microsoft 365.

---

## 10. Target DNS Configuration

| Type | Name | Destination | Status |
|---|---|---|---|
| A | @ | 162.255.119.37 | Preserve |
| CNAME | www | parkingpage.namecheap.com | Preserve |
| CNAME | autodiscover | autodiscover.outlook.com | Keep |
| MX | @ | brianramirez-xyz.mail.protection.outlook.com | Keep |
| TXT | @ | Microsoft 365 SPF | Keep |
| TXT | _dmarc | Cloudflare DMARC policy | Keep |

### Expected Email Configuration

- One Microsoft 365 MX record.
- One SPF policy at the root domain.
- One Autodiscover CNAME.
- One DMARC policy.
- DKIM records to be configured separately.

---

## 11. Verification Checklist

### DNS Configuration

- [x] Identified authoritative DNS provider.
- [x] Reviewed existing DNS records.
- [x] Identified legacy Namecheap MX records.
- [x] Identified duplicate SPF policies.
- [x] Remove unused Namecheap MX records.
- [x] Remove unused Namecheap SPF record.
- [x] Verify Microsoft 365 MX record.
- [x] Verify Autodiscover CNAME.
- [x] Confirm DNS propagation.
- [x] Complete Microsoft 365 domain verification.

### Exchange Online Configuration

- [x] Create standard user account.
- [x] Assign Microsoft 365 Business Basic license.
- [x] Provision Exchange Online mailbox.
- [x] Configure primary email address.
- [x] Configure professional email alias.
- [x] Enable sending from aliases.
- [x] Test incoming email.
- [x] Test outgoing email.
- [x] Test professional alias.

### Email Security

- [ ] Configure DKIM.
- [ ] Verify SPF authentication.
- [ ] Verify DMARC authentication.
- [ ] Review DMARC aggregate reports.
- [ ] Configure multifactor authentication.
- [ ] Review email security settings.

---

## 12. Planned Email Configuration

### Standard User Account

Display Name: Brian Ramirez

Primary Email:

`brian@brianramirez.xyz`

Professional Alias:

`brian@brianramirez.xyz`

Administrative Role:

None — Standard User

License:

Microsoft 365 Business Basic

### Design Rationale

Use one licensed mailbox with multiple email
addresses to separate personal and professional
correspondence without requiring an additional
mailbox license.

Sending from the professional alias must be
configured and tested before using it for
job applications.

---

## 13. Root Cause Analysis

### Identified Configuration Issues

1. Legacy Namecheap email forwarding MX records.
2. Duplicate SPF TXT records.

### Probable Contributing Factors

The domain contained DNS records associated with
both Namecheap email forwarding and Microsoft
Exchange Online.

These records created an inconsistent email
configuration.

### Root Cause Status

Configuration conflicts identified.

Microsoft 365 verification failure has not yet
been confirmed resolved.

### Resolution Status

In Progress — awaiting DNS cleanup and successful
Microsoft 365 verification.

---

## 14. Lessons Learned

- Domain registration and DNS hosting are
  separate services.

- Microsoft 365 can use externally hosted DNS.

- Cloudflare is authoritative for this domain.

- MX records determine incoming email routing.

- Lower MX priority numbers indicate higher
  delivery preference.

- A domain should have only one SPF policy
  at a given DNS name.

- SPF, DKIM, and DMARC work together to
  support email authentication.

- DNS changes may require propagation time.

- Existing DNS records should be reviewed
  before making changes.

- Administrative accounts should remain
  separate from standard user accounts.

---

## 15. Skills Demonstrated

### Cloud Administration

- Microsoft 365 Business Administration
- Microsoft Entra ID
- Exchange Online Administration
- Cloud Infrastructure Management

### DNS and Networking

- DNS Zone Management
- Authoritative Nameservers
- MX Record Configuration
- TXT Record Configuration
- CNAME Record Configuration
- DNS Propagation Troubleshooting
- Domain Integration

### Cybersecurity

- Email Authentication
- SPF Configuration
- DMARC Monitoring
- Email Spoofing Prevention
- Identity and Access Management
- Least Privilege
- Administrative Account Separation

### IT Operations

- Incident Investigation
- Root Cause Analysis
- Technical Troubleshooting
- Configuration Management
- Technical Documentation
- Change Management

---

## 16. Final Resolution

### Resolution Date

Pending.

### Final Verification

Pending.

### Lessons Learned

Update this section after Microsoft 365
successfully verifies the DNS configuration.

---

## 17. Related Documentation

- [[Initial Account Configuration]]
- [[Global Administrator Account Configuration]]
- [[Break-Glass Account Configuration]]
- [[Microsoft 365 Tenant Setup]]
- [[Domain Configuration - brianraul.xyz]]
- [[Exchange Online Configuration]]
- [[Email Security - SPF DKIM DMARC]]

---

## 18. Reference Links

- [Microsoft 365 Admin Center](https://admin.microsoft.com/)
- [Microsoft Entra Admin Center](https://entra.microsoft.com/)
- [Exchange Admin Center](https://admin.exchange.microsoft.com/)
- [Cloudflare Dashboard](https://dash.cloudflare.com/)
- [Namecheap](https://www.namecheap.com/)

---

## 19. Change Log

| Date       | Change                                          | Status   |
| ---------- | ----------------------------------------------- | -------- |
| 2026-12-22 | Reviewed Microsoft 365 DNS verification error   | Complete |
| 2026-12-22 | Identified Cloudflare authoritative nameservers | Complete |
| 2026-12-22 | Identified legacy Namecheap MX records          | Complete |
| 2026-12-22 | Identified duplicate SPF policies               | Complete |
| 2026-12-22 | Developed DNS remediation plan                  | Complete |
| Pending    | Remove legacy DNS records                       | Pending  |
| Pending    | Verify Exchange Online DNS configuration        | Pending  |
| Pending    | Test email delivery                             | Pending  |