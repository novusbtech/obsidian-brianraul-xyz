## **Interview talking point**s

Question/interview prep: **Want to be able to explain after you've finished:** why admin and daily accounts are separate, and what the break-glass account is for.

##### **Question 1: Why did you separate your admin and daily accounts?**

*In my Microsoft 365 homelab, I separated my standard user account from my Global Administrator account to follow the principle of least privilege.*

*My standard account is used for everyday activities, such as email and Microsoft 365 applications, while my administrative account is reserved for privileged tenant management.*

*The reason behind this design is that everyday accounts are more frequently exposed to phishing, malicious attachments, and credential theft. If my standard account were compromised, the attacker would not automatically gain administrative control of the tenant.*

*This architecture reduces the attack surface and improves accountability when reviewing privileged activity.*

##### **Question 2: What is a break-glass account, and why did you create one?**

*A break-glass account is a dedicated emergency administrative account that provides a recovery path if normal administrative access becomes unavailable.*

*I created one in my Microsoft 365 tenant to account for scenarios such as administrative lockouts, authentication failures, or misconfigured access policies.*

*The purpose is to maintain administrative control of the tenant during an emergency. It is not an account I would use for everyday activities or routine administration.*

*I would also protect the account with independent authentication controls, monitor its usage, and periodically validate that it remains accessible.*

##### **Question 3: What security principles did you apply?**

*The primary security principles I applied were least privilege, role-based access control, privileged account separation, and defense in depth.*

*I also incorporated business continuity and risk mitigation by establishing an emergency access account.*

*Rather than simply configuring Microsoft 365 for functionality, I wanted to design the environment with security, accountability, and recoverability in mind.*

#### **IAM and Professional Takeaway**

This exercise provided practical experience troubleshooting identity lifecycle provisioning through Microsoft Entra ID.

It reinforced the importance of validating provisioning results, reviewing error reports, identifying root causes, and correcting source data before retrying an operation.

**Interview talking point:**

"While configuring a simulated corporate environment in Microsoft Entra ID, I encountered a failure during bulk user provisioning. Although the CSV uploaded successfully, the accounts were not created. I downloaded and reviewed the bulk-operation results file, identified an incorrect tenant domain in the CSV, and isolated the issue to the source data. This reinforced the importance of validating provisioning outcomes rather than assuming a successful file upload means successful account creation."

##### Interview Talking Point

"During my Microsoft 365 IAM homelab, I encountered a service provisioning limitation where successfully created Entra ID users were unavailable as Exchange distribution list members. I identified the licensing dependency and documented the limitation rather than creating duplicate identities or introducing unnecessary licensing costs."