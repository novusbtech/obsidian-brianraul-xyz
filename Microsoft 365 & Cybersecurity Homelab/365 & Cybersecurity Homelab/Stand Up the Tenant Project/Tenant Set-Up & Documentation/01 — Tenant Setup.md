## Task 1: Stand up the tenant
- Buy a domain (I use namecheap.com) and sign up for Microsoft 365 Business Basic
- Add and verify the custom domain in the admin center(admin.microsoft.com), and set it as the default. Configuration will be needed, Microsoft should walk you through this. DNS setup with the domain registrar will be needed.
- Create a dedicated admin account, separate from your daily-use account
- Confirm security defaults are on and register MFA with the Authenticator app
- Create a break-glass account: cloud-only on the .onmicrosoft.com domain, long random password stored offline.


# Break-Glass Account Configuration

**Status:** In Progress  
**Account Type:** Cloud-only  
**Domain:** .onmicrosoft.com  
**Role:** Global Administrator  
**License:** None

## Purpose
Maintain emergency administrative access
if normal administrator authentication fails.

## Security Principles
- Identity separation
- Emergency access
- Redundancy
- Authentication resilience

## Authentication Method
Pending configuration

## Validation
Tested with documentation in 04 - Troubleshooting

## Evidence
Insert sanitized screenshots here.

## References
- Microsoft Entra Emergency Access Account Guidelines
