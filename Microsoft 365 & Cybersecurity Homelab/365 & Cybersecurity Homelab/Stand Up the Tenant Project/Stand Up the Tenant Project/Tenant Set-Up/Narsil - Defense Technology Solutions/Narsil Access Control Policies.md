# Narsil Defense Technologies — Access Control Policies

> **Document type:** Access control policy baseline  
> **Platform:** Microsoft Entra ID and Microsoft 365  
> **Status:** Proposed policy baseline; implementation and approval pending  
> **Last updated:** 2026-12-28

## 1. Purpose

This policy establishes the baseline rules for requesting, approving, granting, reviewing, and removing access to Narsil systems and information.

It is a lab policy proposal. It should not be represented as an approved corporate policy until formally reviewed and approved by the appropriate authority.

## 2. Scope

This policy applies to:

- Employee identities in the Narsil Entra ID directory
- Microsoft 365 services used by the lab
- Security groups and application access
- Entra administrative roles
- Access changes resulting from onboarding, transfers, and offboarding

## 3. Policy Principles

### 3.1 Least privilege

Grant the minimum access necessary to perform an approved job function. Avoid broad permissions when a narrower role or resource-specific group is available.

### 3.2 Need to know

Access to information should be based on a legitimate business requirement, not simply an employee's seniority or department.

### 3.3 Individual accountability

Each user must operate through their own identity. Password sharing and untracked shared accounts are prohibited by this baseline.

### 3.4 Separation of duties

Where practical, the person requesting access, approving access, and implementing privileged access should not all be the same person.

### 3.5 Default deny

Access should not be granted until the required approval and authorization checks are complete.

## 4. Access Request and Approval Process

A standard access request should record:

- Requesting employee
- Resource, application, group, or role requested
- Business justification
- Required access level
- Duration, if temporary
- Employee's manager
- Resource owner or other required approver
- Date approved and date implemented

### Approval flow

1. Employee or authorized manager submits the request.
2. Manager confirms the business need.
3. Resource owner or designated administrator reviews the requested permissions.
4. Privileged access receives additional scrutiny and approval.
5. Authorized IT personnel implement the approved change.
6. The requester or manager validates that the correct access was granted.
7. The request and implementation evidence are retained according to the lab's recordkeeping process.

## 5. User Access Categories

| Category | Baseline access principle |
|---|---|
| Executive leadership | Business resources required for executive duties; no automatic administrative privilege |
| IT management | Management and technical access justified by assigned responsibilities |
| IT support | Limited support permissions appropriate to assigned tasks |
| Standard employees | Approved business applications and resources required for their work |
| Privileged administrators | Explicitly approved, tightly scoped, monitored administrative access |

A job title alone is not sufficient authorization for a directory role.

## 6. Authentication Requirements

The proposed baseline requires:

- Individual user accounts
- Strong, unique passwords or supported passwordless authentication
- MFA for users, with stronger methods prioritized for administrators
- Secure handling of temporary credentials
- Prompt investigation of suspicious sign-in activity
- No sharing of passwords, MFA codes, or recovery credentials

The actual enforcement method depends on the tenant's available licensing and configured authentication policies.

## 7. Privileged Access Policy

- Global Administrator should be reserved for tasks that genuinely require that level of access.
- Prefer narrower built-in administrative roles.
- Separate daily-use and administrative identities where appropriate.
- Require strong MFA for privileged identities.
- Use eligible, time-limited activation where supported.
- Record the justification, approver, scope, and review date for each assignment.
- Review privileged assignments regularly and remove unnecessary access promptly.

## 8. Access Reviews

Managers and resource owners should periodically confirm that access remains appropriate.

A review should identify:

- Users who no longer require access
- Excessive or conflicting permissions
- Dormant or unnecessary accounts
- Temporary access that has expired
- Privileged roles that are no longer justified
- Group memberships that no longer match job responsibilities

Record the reviewer, review date, findings, and remediation actions. The review frequency should be established by the organization; this lab has not yet established a completed review cycle.

## 9. Joiner, Mover, and Leaver Controls

### Joiner

Create an identity only after an authorized onboarding request. Verify profile attributes and manager details, then grant approved access based on the employee's role.

### Mover

When an employee changes job or department, reassess existing permissions. Remove access that is no longer required before or as new access is granted, where practical.

### Leaver

After an authorized departure notice:

1. Disable the user's sign-in.
2. Revoke active sessions where appropriate.
3. Remove group memberships and application access as required.
4. Review ownership of files, mailboxes, and business processes.
5. Handle licenses and data retention according to approved procedures.
6. Preserve audit evidence and document completion.

## 10. Exceptions

Any exception should include:

- Business justification
- Specific access requested
- Risk and compensating controls
- Named approver
- Expiration or review date

Exceptions should be limited in scope and duration.

## 11. Enforcement and Review

The policy owner should review this baseline when the lab's services, user roles, or security configuration change. Policy language must be updated when actual implementation differs from the documented design.

## 12. Related Documentation

- [[Narsil Company Overview]]
- [[Narsil Organizational Structure]]
- [[Narsil User Provisioning]]
- [[Narsil Role Assignments]]
- [[Narsil Security Architecture]]
- [[Narsil Security Groups]]
