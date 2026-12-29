# Narsil Defense Technologies — Security Architecture

> **Document type:** Security architecture overview and target-state design  
> **Platform:** Microsoft 365 and Microsoft Entra ID  
> **Status:** Initial design; distinguish implemented controls from planned controls  
> **Last updated:** 2026-12-28

## 1. Purpose

This document describes the security architecture for the Narsil identity and productivity lab. It establishes the security principles and control areas that should guide the configuration of Microsoft 365 and Microsoft Entra ID.

This is an educational lab design, not a certified production security architecture or an assertion of compliance with any government or defense standard.

## 2. Architecture Overview

The current lab uses Microsoft 365 and Microsoft Entra ID as its cloud identity foundation.

```text
Narsil employees
      |
      v
Microsoft Entra ID
      |
      +-- User identities and profile attributes
      |
      +-- Authentication and MFA controls
      |
      +-- Groups and access assignments
      |
      +-- Administrative role governance
      |
      v
Microsoft 365 services and approved resources
```

The diagram represents the logical design. Individual controls and service integrations must be configured and tested before they can be described as operational.

![[Narsil IAM Architecture.png]]
## 3. Core Security Principles

### Identity as the security boundary

Every employee should use an individually assigned identity. Shared accounts should be avoided except for a documented, controlled technical requirement.

### Least privilege

Users and administrators should receive only the permissions necessary to perform their approved responsibilities.

### Separation of duties

Routine user activity, IT support, and privileged administration should be separated where practical. Administrative accounts should not be used as everyday accounts.

### Strong authentication

MFA should protect user and administrator sign-ins. Stronger authentication methods should be prioritized for privileged identities where supported.

### Lifecycle management

Access should change when an employee joins, changes roles, or leaves the organization.

### Accountability and auditability

Administrative changes and access decisions should be attributable to an individual identity and supported by appropriate logs and approvals.

## 4. Identity and Access Layer

Microsoft Entra ID provides the central directory for the lab.

Key areas to configure and validate:

- User identity and profile management
- Authentication methods and MFA
- Security groups and role assignments
- Conditional Access, where licensing and configuration support it
- Administrative role separation
- Sign-in and audit log review
- Account disablement and access revocation during offboarding

## 5. Privileged Access

Privileged access should be tightly controlled.

- Avoid using a Global Administrator account for routine work.
- Use separate administrative identities when appropriate.
- Keep the number of privileged accounts to a minimum.
- Protect privileged accounts with strong MFA.
- Use time-bound or just-in-time privilege activation where available.
- Maintain a documented emergency-access process.
- Monitor privileged sign-ins and role changes.

Do not assume that these controls are enabled merely because they are documented here.

## 6. Endpoint and Service Protection

The broader target architecture should consider:

- Supported and patched operating systems
- Endpoint protection and detection
- Device compliance and device identity
- Secure configuration baselines
- Protection of business data
- Backup and recovery
- Security logging and alert review

Specific products, integrations, and configurations should be added to this document only after they are selected and tested in the lab.

## 7. Logging and Monitoring

The security operations process should define:

- Which Entra sign-in and audit logs are reviewed
- Which events require investigation
- Who is responsible for reviewing alerts
- How findings and remediation are documented
- How long logs are retained, based on available licensing and policy

Useful events include repeated failed sign-ins, suspicious authentication activity, changes to privileged role assignments, and unexpected account or group changes.

## 8. Implementation Status

| Control area | Current documentation status |
|---|---|
| Entra ID user provisioning | Implemented for the initial 12 accounts |
| Company and organizational attributes | Entered during provisioning; verify directory accuracy |
| Manager relationships | Defined in the organizational design; verify actual assignments |
| Entra administrative roles | No roles assigned to the initial three accounts at creation |
| MFA | Configuration and enforcement require verification |
| Conditional Access | Configuration requires verification |
| Security groups and resource permissions | Design and implementation require documentation |
| Audit and sign-in monitoring | Review process requires implementation and testing |
| Endpoint security | Not established by the user-provisioning work alone |

## 9. Security Limitations

The lab must not be used to store classified, controlled unclassified, export-controlled, or real customer-sensitive defense information. A Microsoft 365 lab tenant does not become suitable for regulated defense workloads simply by adopting defense-contractor terminology or documenting security policies.

## 10. Related Documentation

- [[Narsil Company Overview]]
- [[Narsil User Provisioning]]
- [[Narsil Role Assignments]]
- [[Narsil Access Control Policies]]
- [[Narsil Security Groups]]
