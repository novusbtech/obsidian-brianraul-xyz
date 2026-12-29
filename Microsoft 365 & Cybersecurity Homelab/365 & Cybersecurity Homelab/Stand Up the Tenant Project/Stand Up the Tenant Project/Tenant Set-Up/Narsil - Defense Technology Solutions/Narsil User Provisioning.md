# Narsil Defense Technologies — User Provisioning

> **Document type:** Identity lifecycle and onboarding procedure  
> **Platform:** Microsoft Entra ID  
> **Tenant domain:** `brianraulsystems.****************com`  
> **Status:** Initial user provisioning completed; lifecycle procedure documented  
> **Last updated:** 2026-12-28

## 1. Purpose

This document records how Narsil user identities were created in Microsoft Entra ID and establishes a repeatable process for future onboarding, changes, and offboarding.

User provisioning is the creation and configuration of a digital identity. It does not, by itself, grant access to every company resource. Access should be assigned separately according to job responsibilities and approved business need.

## 2. Provisioning Environment

- **Directory:** Microsoft Entra ID
- **Tenant:** `brianraulsystems.**************.com`
- **Company attribute:** Narsil
- **Provisioning methods used:** Individual account creation and bulk CSV import
- **Usage location:** United States, as entered for the planned accounts

## 3. Initial Manually Created Accounts

The first three users were created individually:

| User | Job title | Initial provisioning method |
|---|---|---|
| Daniel Morgan | CEO | Manual creation |
| Alex Parker | IT Manager | Manual creation |
| Ethan Brooks | IT Support Specialist | Manual creation |

These accounts were created without assigning Microsoft Entra administrative roles or Microsoft 365 licenses at the time of creation.

## 4. Bulk Provisioning

The remaining nine users were provisioned using the Microsoft Entra ID bulk user creation workflow and the downloadable CSV template:

1. Maya Collins
2. Sarah Mitchell
3. Emma Reed
4. David Chen
5. Noah Patel
6. Olivia Bennett
7. Liam Carter
8. Ava Thompson
9. Lucas Rivera

The CSV was populated with the required user information, including the intended usernames, company information, and profile fields. The completed CSV was uploaded through the Entra bulk operations interface.

## 5. Troubleshooting: Initial CSV Import Failure

The initial bulk operation did not complete successfully because the wrong domain had been entered in the domain field of the CSV.

### Diagnostic process

1. Reviewed the failed bulk operation in Microsoft Entra ID.
2. Downloaded the results file from the **Bulk operations** area.
3. Examined the results file to identify the row-level failure information.
4. Determined that the domain value in the CSV was incorrect.
5. Corrected the domain to the tenant's intended domain: `brianraullab.onmicrosoft.com`.
6. Uploaded the corrected CSV and reviewed the resulting operation.

### Outcome

The corrected bulk operation succeeded. The remaining users were successfully provisioned, and the user verified that all planned accounts had been created.

### Lesson learned

Do not rely only on the overall status of a bulk operation. Download and review the results file when an import fails. The row-level results can identify incorrect values and help isolate the cause without recreating the entire process.

## 6. Post-Provisioning Validation

After creating accounts, verify the following in Entra ID:

- All expected users appear in the directory.
- User principal names use the intended tenant domain.
- Display names and profile attributes are correct.
- Accounts have the intended enabled/disabled state.
- Company, department, job title, and usage location are accurate.
- Manager relationships are assigned and verified.
- No unapproved administrative roles or licenses have been assigned.

The user confirmed that all planned users were successfully provisioned. Manager relationship validation and any later changes should be recorded separately.

## 7. Standard Onboarding Procedure

For future Narsil users:

1. Obtain an approved onboarding request.
2. Confirm the employee's identity, name, job title, department, manager, and start date.
3. Determine the required username and naming convention.
4. Create the account individually or prepare the approved bulk CSV.
5. Validate the tenant domain and required CSV fields before upload.
6. Review the bulk operation results file after processing.
7. Confirm the user profile and manager relationship.
8. Assign only approved groups, licenses, and application access.
9. Require appropriate authentication and security registration before granting access to protected resources.
10. Record completion and the approval reference.

## 8. Changes and Offboarding

**Changes:** Update job title, department, manager, groups, and access when an employee changes roles. Reassess existing access rather than simply adding new permissions.

**Offboarding:** Following an authorized departure notice, disable sign-in promptly, revoke active sessions where appropriate, remove or reassess access and group memberships, and handle licenses and data according to the organization's approved retention and handover procedures. Preserve required records and obtain the necessary approvals.

These are documented procedures; do not mark a lifecycle action as completed until it has actually been performed and verified.

## 9. Security Considerations

- Use unique, securely delivered temporary credentials.
- Require password change at first sign-in where supported and appropriate.
- Use multifactor authentication (MFA) for accounts.
- Do not place passwords or secrets in this note, CSV files stored in shared locations, or screenshots.
- Do not assign administrative roles as part of routine user creation.
- Apply least privilege and document access approvals.

## 10. Related Documentation

- [[Narsil Organizational Structure]]
- [[Narsil Role Assignments]]
- [[Narsil Security Architecture]]
- [[Narsil Access Control Policies]]
- [[Narsil Security Groups]]
