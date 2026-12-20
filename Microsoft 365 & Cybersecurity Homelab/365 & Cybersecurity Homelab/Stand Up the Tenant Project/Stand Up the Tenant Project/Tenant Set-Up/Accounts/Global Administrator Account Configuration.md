
# Global Administrator Account Configuration

**Status:** In Progress  
**Date Created:**  
**Last Updated:**  
**Project:** Microsoft 365 & Cybersecurity Homelab

---

## 1. Account Information

- **Account Type:** Cloud-only
- **Identity Provider:** Microsoft Entra ID
- **Domain:** [Tenant].onmicrosoft.com
- **Assigned Role:** Global Administrator
- **License:** None, if administrative access only
- **Account Purpose:** Privileged tenant administration
- **Authentication Method:** [Document method]

---

## 2. Objective

Create a dedicated privileged administrator
identity to manage the Microsoft 365 tenant
without using the initial or daily-use account
for routine administrative operations.

---

## 3. Technical Background

Microsoft Entra ID provides role-based access
control (RBAC) to manage administrative
permissions within a Microsoft tenant.

The Global Administrator role provides
extensive administrative control over
Microsoft Entra ID and Microsoft 365 services.

Because of its elevated privileges, this
account requires additional protection.

---

## 4. Prerequisites

- Existing Microsoft 365 tenant
- Authorized administrator access
- Microsoft Entra Admin Center access
- Secure authentication method
- Unique, randomly generated password

---

## 5. Implementation Steps

### Step 1 — Create Administrative User

- Sign in to Microsoft Entra Admin Center.
- Navigate to Identity > Users.
- Create a new cloud-only user.
- Select the tenant's .onmicrosoft.com domain.

### Step 2 — Assign Administrative Role

- Navigate to the user's assigned roles.
- Assign the Global Administrator role.
- Verify the role assignment.

### Step 3 — Configure Authentication

- Register a secure authentication method.
- Configure MFA as required.
- Prefer phishing-resistant authentication.
- Verify successful authentication.

### Step 4 — Review Licensing

- Confirm whether a product license is required.
- Avoid unnecessary Microsoft 365 licenses.
- Reserve the account for administration.

### Step 5 — Validate Administrative Access

- Open a separate private browser session.
- Sign in using the dedicated admin identity.
- Verify access to the administrative portals.
- Confirm assigned administrative permissions.

---

## 6. Screenshots & Evidence

### User Account Creation
[Insert sanitized screenshot]

### Assigned Administrative Role
[Insert sanitized screenshot]

### Authentication Configuration
[Insert sanitized screenshot]

### Administrative Access Validation
[Insert sanitized screenshot]

---

## 7. Validation & Testing

- [x] Dedicated administrator account created
- [ ] Cloud-only identity verified
- [ ] Global Administrator role verified
- [ ] MFA configured and validated
- [ ] Licensing reviewed
- [ ] Admin Center access tested
- [ ] Initial account privileges reviewed

---

## 8. Security Considerations

- Separation of standard and privileged accounts
- Role-based access control (RBAC)
- Least privilege
- Multi-factor authentication
- Phishing-resistant authentication
- Privileged access monitoring
- Administrative activity auditing

The Global Administrator account should
not be used for:

- Routine email correspondence
- General web browsing
- Daily productivity activities
- Personal applications

Use lower-privileged administrative roles
when Global Administrator access is not
necessary.

---

## 9. Troubleshooting

**Issue:**  
**Root Cause:**  
**Resolution:**  
**Validation:**  

---

## 10. Lessons Learned

- Understand Microsoft Entra administrative roles.
- Understand privileged identity separation.
- Recognize the risks of excessive permissions.
- Understand the importance of MFA.
- Validate administrative access before
  modifying existing administrator permissions.

---

## 11. Interview Talking Points

I implemented a dedicated privileged
administrator identity within Microsoft
Entra ID to separate administrative
operations from routine user activities.

I configured role-based access control,
validated administrative permissions,
and incorporated secure authentication
to reduce the risk of privileged account
compromise.

---

## 12. References

- Microsoft Entra Admin Center
- Microsoft 365 Admin Center
- Microsoft Learn — Entra Administrative Roles
- [[Initial Account Configuration]]
- [[Break-Glass Account Configuration]]
- [[Identity and Access Management]]
- [[Role-Based Access Control]]
- [[Multi-Factor Authentication]]

---

**Final Status:** Pending validation.
