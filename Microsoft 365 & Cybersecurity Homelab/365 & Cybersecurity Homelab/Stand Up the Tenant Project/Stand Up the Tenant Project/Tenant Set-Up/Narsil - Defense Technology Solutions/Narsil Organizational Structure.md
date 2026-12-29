# Narsil Defense Technologies — Organizational Structure

> **Document type:** Organization chart and reporting relationships  
> **Environment:** Fictional enterprise identity and security lab  
> **Status:** Initial structure; validate relationships in Entra ID  
> **Last updated:** 2026-12-28

## 1. Purpose

This document defines the fictional reporting structure used to organize Narsil's Microsoft Entra ID user accounts. The structure provides a business context for manager attributes, departmental organization, approvals, and access governance.

## 2. Initial Leadership and IT Structure

The following three accounts were created manually:

| Employee | Position | Reporting relationship |
|---|---|---|
| Daniel Morgan | Chief Executive Officer (CEO) | Top-level executive |
| Alex Parker | IT Manager | Reports to Daniel Morgan |
| Ethan Brooks | IT Support Specialist | Reports to Alex Parker |

These are the initial confirmed roles and reporting relationships in the lab design.

## 3. Additional Provisioned Users

The following users were included in the subsequent bulk provisioning exercise:

- Maya Collins
- Sarah Mitchell
- Emma Reed
- David Chen
- Noah Patel
- Olivia Bennett
- Liam Carter
- Ava Thompson
- Lucas Rivera

The users were successfully provisioned through Microsoft Entra ID bulk operations. Their exact job titles, departments, and reporting relationships should be taken from the completed CSV/import records and verified against the directory. Do not infer these attributes from names alone.

## 4. Manager Relationships

The planned manager relationships for the additional users were recorded as follows:

| Employee | Manager |
|---|---|
| Maya Collins | Alex Parker |
| Sarah Mitchell | Daniel Morgan |
| Emma Reed | Sarah Mitchell |
| David Chen | Daniel Morgan |
| Noah Patel | David Chen |
| Olivia Bennett | Daniel Morgan |
| Liam Carter | Olivia Bennett |
| Ava Thompson | Olivia Bennett |
| Lucas Rivera | Olivia Bennett |

The manager relationships above represent the intended organizational hierarchy. Confirm that each relationship has been assigned and saved in Entra ID before treating it as a verified directory state.

## 5. Organizational Design Principles

- **Clear accountability:** Each employee should have an identifiable manager where the role requires one.
- **Separation of duties:** Business leadership, IT administration, and support responsibilities should be distinguishable.
- **Manager-based approvals:** Access requests should be reviewed by the appropriate manager and, where necessary, the system or data owner.
- **Directory accuracy:** Job title, department, company, and manager attributes should reflect the approved organizational record.
- **No automatic privilege:** A management title does not automatically justify an Entra administrative role.

## 6. Entra ID Validation

For each user, review the account's profile in the Microsoft Entra admin center and verify:

- Display name and user principal name
- Job title
- Department
- Company name (`Narsil`)
- Account enabled/disabled state
- Usage location, where applicable
- Manager relationship

## 7. Related Documentation

- [[Narsil Company Overview]]
- [[Narsil User Provisioning]]
- [[Narsil Role Assignments]]
- [[Narsil Access Control Policies]]
- [[Narsil Security Groups]]
