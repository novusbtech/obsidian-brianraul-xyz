---
title: Privileged Account Separation and Emergency Access
date: 2026-12-22
category: Identity & Access Management
project: Microsoft 365 Business Homelab
status: Implemented
tags:
  - Microsoft365
  - MicrosoftEntraID
  - IAM
  - RBAC
  - LeastPrivilege
  - PrivilegedAccess
  - BreakGlass
  - EmergencyAccess
  - ZeroTrust
  - Cybersecurity
  - IdentityGovernance
---

# Privileged Account Separation and Emergency Access

## 1. Objective

Design a secure identity and access management architecture
within my Microsoft 365 Business tenant by separating
standard user accounts, privileged administrative accounts,
and emergency access accounts.

The objective is to minimize the attack surface, reduce
the risk of unauthorized administrative access, and
maintain tenant recoverability during an emergency.

---

## 2. Identity Architecture

### Standard User Account

Purpose:
Daily personal and professional activities.

Responsibilities:
- Email communication
- Microsoft 365 application usage
- Professional correspondence
- Routine productivity activities

Permissions:
- Standard user permissions
- No administrative roles

### Dedicated Global Administrator Account

Purpose:
Privileged Microsoft 365 tenant administration.

Responsibilities:
- Microsoft Entra ID administration
- User and group management
- License administration
- Domain configuration
- Exchange Online administration
- Tenant security configuration
- Administrative role management

Permissions:
- Global Administrator

Usage:
Restricted to administrative tasks.

### Emergency Access (Break-Glass) Account

Purpose:
Emergency recovery of administrative access
to the Microsoft 365 tenant.

Responsibilities:
- Recover tenant access during an administrative lockout.
- Restore administrative control during emergencies.
- Address authentication or access policy failures.

Usage:
Emergency situations only.

---

## 3. Why Administrative and Daily Accounts Are Separate

### Principle of Least Privilege

Users should only have the permissions necessary
to perform their assigned responsibilities.

My daily account does not require Global
Administrator privileges to send email, use
Microsoft 365 applications, or perform routine tasks.

### Reduction of Attack Surface

Daily accounts are exposed to more frequent risks,
including:

- Phishing emails
- Malicious attachments
- Credential theft
- Suspicious websites
- Social engineering
- Session token theft

Separating administrative accounts reduces the
likelihood that compromise of a daily account
will directly result in full tenant compromise.

### Privilege Escalation Prevention

If my daily account is compromised, the attacker
does not automatically inherit Global Administrator
permissions.

Additional security controls would still be
necessary to prevent privilege escalation.

### Separation of Administrative Responsibilities

Dedicated administrative identities provide
a clear distinction between routine user activity
and privileged administrative activity.

### Improved Security Monitoring

Separate accounts make it easier to:

- Identify privileged sign-in activity.
- Review administrative audit logs.
- Investigate suspicious account activity.
- Distinguish routine activity from privileged changes.

---

## 4. Why the Break-Glass Account Exists

A break-glass account is a dedicated emergency
access identity designed to restore administrative
control when normal administrative access fails.

### Potential Emergency Scenarios

- Accidental administrative account lockout.
- Misconfigured Conditional Access policies.
- Authentication method failures.
- Loss of access to an MFA device.
- Identity federation failures, if applicable.
- Accidental removal of administrative permissions.
- Administrative account compromise.

### Business Continuity

The emergency access account provides an
independent recovery mechanism when normal
administrative access is unavailable.

Without a recovery mechanism, an administrator
could lose control of the tenant and require
external assistance to restore access.

### Emergency Access Design

Recommended security controls:

- Cloud-only identity.
- Use the original onmicrosoft.com domain.
- Global Administrator role.
- Strong, unique authentication credentials.
- Authentication methods independent of normal
  administrative authentication dependencies.
- Protection against accidental lockout.
- Secure credential storage.
- No routine email or daily activities.
- Monitoring and alerting for account usage.
- Periodic access validation.
- Documented emergency recovery procedures.

Emergency access should not depend on the
same authentication methods or infrastructure
that could fail during an emergency.

---

## 5. Security Principles Applied

### Least Privilege

Limit permissions to what is necessary for
each identity's responsibilities.

### Role-Based Access Control (RBAC)

Use administrative roles to control access
to Microsoft 365 resources and settings.

### Defense in Depth

Use multiple layers of protection rather than
relying on a single security control.

### Privileged Account Separation

Keep privileged identities separate from
routine user identities.

### Business Continuity

Maintain an emergency recovery mechanism
to preserve administrative access.

### Zero Trust

Minimize implicit trust and require appropriate
authentication and authorization for access.

---

## 6. Risk Mitigation

| Risk | Mitigation |
|---|---|
| Phishing | Separate daily and admin identities |
| Credential compromise | Limit daily account privileges |
| Administrative lockout | Emergency access account |
| Excessive permissions | Least privilege and RBAC |
| Unauthorized changes | Administrative audit logging |
| Authentication failure | Independent recovery methods |
| Tenant takeover | Protect and monitor privileged identities |

---

## 7. Interview Preparation

### Question: Why did you separate your
administrative and daily user accounts?

I separated my administrative and daily user
accounts to implement the principle of least
privilege and reduce the attack surface.

My daily account is used for routine activities,
such as email and Microsoft 365 applications,
while my dedicated administrative account is
reserved for privileged tenant management.

If my daily account were compromised through
phishing or credential theft, it would not
automatically provide an attacker with Global
Administrator privileges.

This separation also improves accountability
and makes privileged activity easier to monitor.

### Question: What is a break-glass account?

A break-glass account is a dedicated emergency
administrative identity used to recover access
to a Microsoft 365 tenant when normal
administrative authentication fails.

For example, if an administrator accidentally
implements an access policy that prevents
administrators from signing in, the emergency
account can provide an independent recovery path.

The account should be securely protected,
monitored, tested periodically, and never
used for routine administrative activities.

### Question: What security principles did
you apply in this project?

- Principle of Least Privilege
- Role-Based Access Control
- Privileged Account Separation
- Defense in Depth
- Zero Trust principles
- Identity and Access Management
- Business Continuity
- Risk Mitigation
- Emergency Access Management

---

## 8. Skills Demonstrated

- Microsoft 365 Administration
- Microsoft Entra ID
- Identity and Access Management (IAM)
- Role-Based Access Control (RBAC)
- Privileged Account Management
- Least Privilege
- Emergency Access Management
- Identity Security
- Risk Management
- Security Architecture
- Business Continuity Planning
- Technical Documentation

---

## 9. Validation Checklist

### Implemented

- [x] Dedicated daily user account.
- [x] Dedicated Global Administrator account.
- [x] Dedicated emergency access account.
- [x] Separation of standard and privileged identities.
- [x] Microsoft 365 Business tenant configuration.
- [x] Custom domain integration.

### Security Validation

- [ ] Confirm daily account has no administrative roles.
- [ ] Verify dedicated administrator authentication.
- [ ] Validate emergency account authentication.
- [ ] Confirm emergency account recovery independence.
- [ ] Configure emergency account sign-in alerts.
- [ ] Document emergency recovery procedures.
- [ ] Establish periodic access review schedule.

---

## 10. Lessons Learned

Administrative privileges should not be
associated with accounts used for everyday
activities.

A compromised standard user account presents
a different level of risk than a compromised
Global Administrator account.

Emergency access must be designed before
an administrative lockout occurs.

Identity security requires both preventive
controls and recovery mechanisms.

---

## 11. Related Documentation

- [[Initial Account Configuration]]
- [[Global Administrator Account Configuration]]
- [[Break-Glass Account Configuration]]
- [[DNS Configuration and Troubleshooting - brianramirez.xyz]]
- [[Microsoft 365 Tenant Setup]]

---

## 12. Change Log

| Date | Change |
|---|---|
| 2026-12-22 | Documented identity separation architecture |
| 2026-12-22 | Documented emergency access strategy |
| 2026-12-22 | Documented least privilege implementation |

03 — IAM/
└── 02 — Narsil Corporate IAM/
    ├── 00 - Narsil Company Overview.md
    ├── 01 - Organizational Structure.md
    ├── 02 - Manual User Provisioning.md
    ├── 03 - Bulk User Provisioning.md
    ├── 04 - Security Groups.md
    ├── 05 - Microsoft 365 Groups.md
    ├── 06 - Distribution Lists.md
    ├── 07 - Shared Mailboxes.md
    └── 08 - Lessons Learned.md 