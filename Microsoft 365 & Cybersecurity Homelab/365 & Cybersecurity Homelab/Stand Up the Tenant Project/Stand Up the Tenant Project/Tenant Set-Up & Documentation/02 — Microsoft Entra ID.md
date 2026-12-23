---
title: Microsoft Entra ID
date: 2026-12-22
category: Identity & Access Management
project: Microsoft 365 Business Homelab
status: Active
tags:
  - MicrosoftEntraID
  - Microsoft365
  - IAM
  - RBAC
  - CloudSecurity
  - IdentityGovernance
  - ZeroTrust
---

# Microsoft Entra ID

## 1. Overview

Microsoft Entra ID, formerly Azure Active Directory
(Azure AD), is Microsoft's cloud-based identity and
access management (IAM) service.

It provides centralized identity management,
authentication, authorization, and access control
for cloud applications and resources.

Within my Microsoft 365 environment, Entra ID
serves as the foundation for managing user
identities and administrative access.

---

## 2. Purpose in My Homelab

My objective is to develop hands-on experience
administering a cloud-based identity environment
that follows enterprise security principles.

I am using Microsoft Entra ID to develop skills in:

- Identity and Access Management (IAM)
- User account administration
- Administrative role management
- Authentication and authorization
- Role-Based Access Control (RBAC)
- Principle of Least Privilege
- Privileged account separation
- Emergency access management
- Cloud identity security
- Technical documentation

---

## 3. Current Environment

| Component | Purpose |
|---|---|
| Microsoft Entra ID | Cloud identity management |
| Microsoft 365 Business Basic | Productivity and email services |
| Microsoft Entra Admin Center | Identity administration |
| Microsoft 365 Admin Center | User and license management |
| Exchange Online | Email and mailbox services |
| Cloudflare | DNS management |
| Obsidian | Technical documentation |

### Custom Domains

- `brianraul.xyz`
- `brianramirez.xyz`

Both domains are associated with the same
Microsoft 365 tenant.

---

## 4. Identity Architecture

### Standard User Account

Purpose:
Daily personal and professional activities.

Responsibilities:
- Sending and receiving email
- Microsoft 365 productivity services
- Professional correspondence
- Routine account activities

Permissions:
- Standard user access
- No administrative roles intended

### Dedicated Global Administrator

Purpose:
Privileged administration of the Microsoft 365
and Microsoft Entra ID environment.

Responsibilities:
- User account management
- Administrative role assignments
- Domain management
- License management
- Tenant configuration
- Security configuration

### Emergency Access Account (Break-Glass)

Purpose:
Maintain a recovery path if normal administrative
access becomes unavailable.

Responsibilities:
- Emergency tenant recovery
- Administrative lockout recovery
- Restoration of administrative access

Usage:
Emergency situations only.

### Architecture Diagram

Microsoft 365 Tenant
│
├── Microsoft Entra ID
│   ├── Standard User
│   ├── Global Administrator
│   └── Emergency Access Administrator
│
├── Exchange Online
│   ├── Primary Email Address
│   └── Professional Email Alias
│
└── Custom Domains
    ├── brianraul.xyz
    └── brianramirez.xyz

---

## 5. Core Identity Concepts

### Authentication

Authentication verifies the identity of a user.

It answers:

"Who are you?"

Examples:
- Username and password
- Microsoft Authenticator
- Multifactor authentication
- Passwordless authentication
- Security keys

### Authorization

Authorization determines what an authenticated
identity is permitted to access or perform.

It answers:

"What are you allowed to do?"

Examples:
- Accessing Microsoft 365 services
- Managing user accounts
- Assigning licenses
- Configuring tenant settings
- Managing administrative roles

### Identity

A digital representation of a user, application,
or service that can be authenticated and granted
access to resources.

---

## 6. Security Principles Applied

### Principle of Least Privilege

Users should receive only the permissions
necessary to perform their responsibilities.

My daily account does not require administrative
privileges to access email or Microsoft 365
productivity services.

### Role-Based Access Control (RBAC)

Administrative permissions are assigned through
roles that define the actions an identity can
perform within the tenant.

Examples of Microsoft Entra roles:

- Global Administrator
- User Administrator
- Authentication Administrator
- Exchange Administrator
- Security Reader
- Global Reader

My long-term objective is to use more granular
administrative roles whenever possible rather
than relying on Global Administrator privileges.

### Privileged Account Separation

Standard and administrative identities are kept
separate to reduce the risk of administrative
compromise.

A compromised daily account should not
automatically provide Global Administrator access.

### Defense in Depth

Multiple security controls should work together
to protect identities and resources.

Examples:
- Strong authentication
- Least privilege
- Administrative account separation
- Sign-in monitoring
- Emergency access planning

### Zero Trust

Access should not be implicitly trusted.

Core principles:

- Verify explicitly.
- Use least-privileged access.
- Assume breach.

---

## 7. Emergency Access Management

A break-glass account is a dedicated emergency
administrative identity designed to preserve
tenant recoverability.

### Potential Emergency Scenarios

- Administrative account lockout
- Authentication service disruption
- Misconfigured access policies
- Loss of normal authentication methods
- Accidental administrative access changes

### Recommended Controls

- Cloud-only emergency identity
- Original onmicrosoft.com domain
- Strong, independent authentication methods
- Secure credential storage
- No routine account usage
- Sign-in monitoring and alerting
- Periodic access validation
- Documented recovery procedures

### Related Documentation

[[Break-Glass Account Configuration]]

[[Privileged Account Separation and Emergency Access]]

---

## 8. Microsoft Entra ID vs. Active Directory

| Feature | Microsoft Entra ID | Active Directory Domain Services |
|---|---|---|
| Environment | Cloud-based | Traditionally on-premises |
| Primary purpose | Cloud identity and access | Domain identity and access |
| Authentication | SAML, OAuth 2.0, OIDC | Kerberos, NTLM |
| Administration | Entra Admin Center | Active Directory tools |
| Access management | Cloud roles and application access | Groups, permissions and GPO |
| Primary use | Cloud applications | Domain-joined resources |

Microsoft Entra ID is not simply a cloud-hosted
version of traditional Active Directory.

Both technologies can coexist in a hybrid
identity environment.

---

## 9. Hands-On Experience

### Implemented

- [x] Microsoft 365 tenant setup
- [x] Dedicated Global Administrator account
- [x] Dedicated emergency access account
- [x] Standard daily-use account
- [x] Administrative account separation
- [x] Custom domain integration
- [x] Microsoft 365 license assignment
- [x] Email alias configuration
- [x] DNS configuration troubleshooting
- [x] Identity architecture documentation

### Security Validation and Future Development

- [x] Verify standard user administrative roles
- [x] Validate emergency account recovery access
- [x] Configure emergency account monitoring
- [x] Review authentication methods
- [x] Review security defaults
- [x] Validate multifactor authentication
- [x] Review sign-in logs
- [x] Review audit logs
- [x] Practice granular role assignments
- [x] Explore Conditional Access
- [ ] Explore Privileged Identity Management
- [ ] Explore Identity Governance

Some advanced features require additional
Microsoft Entra licensing.

---

## 10. Microsoft Entra Licensing

### Microsoft Entra ID Free

Provides foundational identity management
capabilities, including user and group
management and basic administrative roles.

### Microsoft Entra ID P1

Provides additional capabilities such as
Conditional Access.

### Microsoft Entra ID P2

Provides additional capabilities such as
Privileged Identity Management and
risk-based identity protection.

### Current Environment

Microsoft 365 Business Basic.

Verify feature availability and licensing
requirements before implementing advanced
identity security controls.

---

## 11. Administrative Portals

- [Microsoft Entra Admin Center](https://entra.microsoft.com/)
- [Microsoft 365 Admin Center](https://admin.microsoft.com/)
- [Exchange Admin Center](https://admin.exchange.microsoft.com/)
- [Microsoft My Account](https://myaccount.microsoft.com/)

---

## 12. Interview Preparation

### What is Microsoft Entra ID?

Microsoft Entra ID is Microsoft's cloud-based
identity and access management platform.

It allows organizations to centrally manage
user identities, authentication, administrative
roles, and access to cloud applications
and resources.

### How have you used Microsoft Entra ID?

I used Microsoft Entra ID within my Microsoft
365 Business homelab to establish a cloud
identity environment.

I created separate standard, privileged,
and emergency access identities to support
least privilege and administrative security.

I also integrated custom domains, configured
email aliases, troubleshot DNS records,
and documented my configuration decisions
and security procedures.

### What is the difference between
authentication and authorization?

Authentication verifies who the user is.

Authorization determines what the authenticated
user is permitted to access or perform.

### Why separate administrative accounts
from standard user accounts?

Separating accounts reduces privileged
exposure during everyday activities.

If a standard account is compromised,
the attacker does not automatically receive
administrative privileges.

### What is a break-glass account?

A break-glass account is a dedicated emergency
administrative identity that provides a recovery
path when normal administrative access fails.

It should be securely protected, monitored,
and reserved for emergency use.

### What is Role-Based Access Control?

RBAC is a method of assigning permissions
based on defined roles.

It supports least privilege by allowing
administrators to grant specific capabilities
rather than unrestricted access.

---

## 13. Skills Demonstrated

- Microsoft Entra ID
- Microsoft 365 Administration
- Identity and Access Management (IAM)
- Role-Based Access Control (RBAC)
- Least Privilege
- User Account Administration
- Privileged Account Management
- Emergency Access Management
- Cloud Identity Security
- Domain Integration
- DNS Troubleshooting
- Technical Documentation
- Security Risk Mitigation

---

## 14. Related Documentation

- [[Initial Account Configuration]]
- [[Global Administrator Account Configuration]]
- [[Break-Glass Account Configuration]]
- [[Privileged Account Separation and Emergency Access]]
- [[DNS Configuration and Troubleshooting - brianramirez.xyz]]
- [[Microsoft 365 Tenant Setup]]

---

## 15. Key Takeaway

Microsoft Entra ID is the identity and access
management foundation of my Microsoft 365
environment.

My objective is to build a secure, manageable,
and recoverable cloud identity infrastructure
while developing practical skills applicable
to enterprise IT and cybersecurity environments.