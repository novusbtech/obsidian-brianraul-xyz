
# Initial Account Configuration

**Status:** Completed  
**Date Created:**  
**Last Updated:**  
**Project:** Microsoft 365 & Cybersecurity Homelab

---

## 1. Account Information

- **Account Type:** Cloud-only
- **Identity Provider:** Microsoft Entra ID
- **Tenant:** Microsoft 365
- **Initial Domain:** [Tenant].onmicrosoft.com
- **Custom Domain:** [Custom Domain]
- **Subscription:** Microsoft 365 Business Basic
- **Account Purpose:** Initial tenant provisioning
- **Initial Role:** Global Administrator
- **Current Role:** [Verify assigned roles]
- **License:** Microsoft 365 Business Basic

---

## 2. Objective

Establish the initial Microsoft 365 tenant,
purchase the Business Basic subscription, and
configure the custom domain.

This account served as the foundational identity
for provisioning and managing the environment.

---

## 3. Technical Background

A Microsoft 365 tenant is a dedicated cloud
environment that provides centralized identity,
authentication, authorization, and management
of Microsoft cloud services.

Microsoft Entra ID serves as the identity
and access management platform for the tenant.

---

## 4. Prerequisites

- Internet connection
- Valid contact information
- Payment method
- Custom domain registration
- Access to domain registrar and DNS settings

---

## 5. Implementation Steps

### Step 1 — Create Microsoft 365 Account

- Register for Microsoft 365 Business Basic.
- Establish the initial .onmicrosoft.com domain.
- Create the initial administrator identity.

### Step 2 — Establish the Tenant

- Complete subscription registration.
- Access the Microsoft 365 Admin Center.
- Verify tenant provisioning.

### Step 3 — Connect Custom Domain

- Add the custom domain to Microsoft 365.
- Verify domain ownership using DNS.
- Configure required DNS records.
- Verify domain status.

### Step 4 — Establish Account Separation

- Create a dedicated Global Administrator.
- Create a cloud-only emergency access account.
- Separate routine activities from privileged access.

---

## 6. Screenshots & Evidence

### Microsoft 365 Subscription
[Insert sanitized screenshot]

### Tenant Configuration
[Insert sanitized screenshot]

### Custom Domain Verification
[Insert sanitized screenshot]

---

## 7. Validation & Testing

- [x] Microsoft 365 tenant provisioned
- [x] Microsoft 365 Admin Center accessible
- [x] Custom domain connected
- [ ] Subscription status verified
- [ ] DNS configuration validated
- [ ] Authentication settings verified
- [ ] Initial account privileges reviewed

---

## 8. Security Considerations

- Multi-factor authentication (MFA)
- Least privilege
- Separation of administrative identities
- Secure credential management
- Domain ownership verification
- Emergency administrative access

The initial account should not retain
unnecessary administrative privileges once
dedicated administrative and emergency
access accounts have been validated.

---

## 9. Lessons Learned

- Document the tenant provisioning process.
- Understand the importance of the initial
  .onmicrosoft.com domain.
- Understand custom domain verification.
- Separate standard and privileged identities.
- Maintain secure administrative recovery access.

---

## 10. Interview Talking Points

I provisioned a Microsoft 365 Business Basic
tenant, configured a custom domain, and
established the foundation for centralized
identity and access management using
Microsoft Entra ID.

I also implemented separate administrative
and emergency access identities to support
security and operational resilience.

---

## 11. References

- Microsoft 365 Admin Center
- Microsoft Entra Admin Center
- Microsoft Learn
- [[Global Administrator Account Configuration]]
- [[Break-Glass Account Configuration]]
- [[Custom Domain Configuration]]

---

**Final Status:** Initial provisioning completed;
security validation in progress.
