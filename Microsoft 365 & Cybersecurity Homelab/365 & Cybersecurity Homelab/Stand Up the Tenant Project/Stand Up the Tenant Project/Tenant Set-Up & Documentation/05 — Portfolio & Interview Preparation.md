## **Interview talking point**s

Question/interview prep: **Want to be able to explain after you've finished:** why admin and daily accounts are separate, and what the break-glass account is for.

**Question 1: Why did you separate your admin and daily accounts?**

In my Microsoft 365 homelab, I separated my standard user account from my Global Administrator account to follow the principle of least privilege.

My standard account is used for everyday activities, such as email and Microsoft 365 applications, while my administrative account is reserved for privileged tenant management.

The reason behind this design is that everyday accounts are more frequently exposed to phishing, malicious attachments, and credential theft. If my standard account were compromised, the attacker would not automatically gain administrative control of the tenant.

This architecture reduces the attack surface and improves accountability when reviewing privileged activity.

**Question 2: What is a break-glass account, and why did you create one?**