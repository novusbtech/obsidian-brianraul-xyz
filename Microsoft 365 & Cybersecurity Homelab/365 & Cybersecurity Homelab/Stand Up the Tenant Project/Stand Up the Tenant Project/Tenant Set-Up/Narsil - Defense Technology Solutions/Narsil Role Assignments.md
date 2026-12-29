# Narsil Defense Technologies — Role Assignments

> **Document type:** Job roles, directory roles, and access governance  
> **Platform:** Microsoft Entra ID  
> **Status:** Initial role model; administrative role assignments not made  
> **Last updated:** 2026-12-28

## 1. Purpose

This document distinguishes between a person's **company job title** and their **Microsoft Entra administrative role**.

These are not interchangeable:

- A **job title** describes a person's responsibility within Narsil.
- An **Entra role** grants specific permissions to administer directory or connected services.
- A **resource role or group membership** grants access to a particular application, team, or resource.

A person should receive only the permissions required for their assigned duties.

## 2. Known Company Job Roles

| User | Company job title | Notes |
|---|---|---|
| Daniel Morgan | Chief Executive Officer | Executive leadership |
| Alex Parker | IT Manager | IT management |
| Ethan Brooks | IT Support Specialist | IT support |

The other nine accounts were successfully provisioned. Their job titles and departments should be copied from the approved user records and verified in Entra ID before adding them to this role register.

## 3. Initial Entra Administrative Role State

At the time of initial provisioning:

- Daniel Morgan was not assigned an Entra administrative role.
- Alex Parker was not assigned an Entra administrative role.
- Ethan Brooks was not assigned an Entra administrative role.
- The initial three accounts were created without Microsoft 365 licenses.
- The nine bulk-provisioned accounts should likewise be checked in Entra ID before asserting their current role or license state.

**Important:** The IT Manager job title does not automatically make Alex Parker a Global Administrator. Similarly, the CEO title does not automatically require directory-wide administrative privileges.

## 4. Role-Based Access Control (RBAC) Model

Narsil will use role-based access control as its guiding model.

1. Define the work a user must perform.
2. Identify the resources needed to perform that work.
3. Select the narrowest suitable role or group.
4. Obtain approval from the appropriate manager or resource owner.
5. Assign the access.
6. Validate that the user can perform the approved task without unnecessary permissions.
7. Review and remove access when it is no longer required.

## 5. Administrative Role Governance

Administrative roles should be assigned only when a documented administrative responsibility requires them.

Before assigning an Entra role, record:

| Field | Required record |
|---|---|
| User | Named account receiving the role |
| Role | Exact Entra role name |
| Business justification | Why the privilege is required |
| Scope | Tenant-wide or supported narrower scope |
| Approver | Authorized approver |
| Assignment type | Eligible or active, where supported |
| Start/review date | When assignment begins and when it is reviewed |
| Removal date | When temporary access ends, if applicable |

Prefer least-privileged built-in roles over Global Administrator. Use privileged identity management and time-limited activation where the licensing and configuration support them.

## 6. Proposed Role Separation

The following is a design principle, not a record of implemented assignments:

- **Executive leadership:** Business oversight and approval; no default directory administration.
- **IT management:** IT governance, service oversight, and approval of technical work; administrative permissions only when specifically justified.
- **IT support:** Routine support tasks using appropriately scoped permissions; no standing tenant-wide privilege by default.
- **Other employees:** Standard user access to approved business resources.

## 7. Role Assignment Register

Maintain a current register here as assignments are approved and implemented.

| User | Entra role | Scope | Status |
|---|---|---|---|
| Daniel Morgan | None recorded at initial creation | N/A | Initially unassigned |
| Alex Parker | None recorded at initial creation | N/A | Initially unassigned |
| Ethan Brooks | None recorded at initial creation | N/A | Initially unassigned |

Do not treat this initial register as a live directory export. Reconcile it with Entra ID whenever assignments change.

## 8. Related Documentation

- [[Narsil Organizational Structure]]
- [[Narsil User Provisioning]]
- [[Narsil Security Architecture]]
- [[Narsil Access Control Policies]]
- [[Narsil Security Groups]]
