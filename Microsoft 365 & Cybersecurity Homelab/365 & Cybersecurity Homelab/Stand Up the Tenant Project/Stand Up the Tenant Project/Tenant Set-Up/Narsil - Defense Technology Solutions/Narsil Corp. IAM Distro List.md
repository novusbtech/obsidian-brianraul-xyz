# Narsil — Distribution Lists

## Project Overview

**Environment:** Narsil Corporate IAM Lab  
**Platform:** Microsoft Exchange Online  
**Status:** Investigated — Licensing Limitation

## Objective

Explore departmental distribution lists to facilitate centralized email communication within the simulated Narsil corporate environment.

## Proposed Distribution Lists

|Distribution List|Department|Intended Members|
|---|---|---|
|NARSIL IT Distribution|IT|3|
|NARSIL HR Distribution|HR|2|
|NARSIL Finance Distribution|Finance|2|
|NARSIL Contracts Distribution|Contracts|4|

## Issue Encountered

While attempting to configure the IT distribution list in the Exchange Admin Center, the simulated Narsil employees did not appear as eligible members.

## Root Cause

The simulated employees were successfully provisioned in Microsoft Entra ID but have not been assigned Microsoft 365 licenses that provide Exchange Online mailboxes.

Their existence in Entra ID does not automatically make them eligible Exchange recipients.

## Resolution Decision

- No additional licenses will be purchased.
    
- No duplicate employee accounts will be created.
    
- Further distribution list creation has been deferred.
    
- Existing employee identities will remain unlicensed.
    
- The available Exchange configuration will be used for future exercises where supported.
    

## IAM and Licensing Lessons Learned

- Identity provisioning and service provisioning are separate processes.
    
- Microsoft Entra ID manages user identities.
    
- Exchange Online requires eligible mail-enabled recipients for email distribution.
    
- Creating an identity does not automatically provision a mailbox.
    
- Licensing requirements must be considered when designing enterprise services.
    
- Technical solutions should account for budget and business requirements.
    

## Validation

- Confirmed simulated employees exist in Microsoft Entra ID.
    
- Confirmed simulated employees do not appear in the Exchange distribution list membership selector.
    
- Identified the licensing limitation.
    
- Documented the decision to defer further distribution list configuration.
    

## Future Improvements

If appropriate Exchange Online licenses become available:

- Provision employee mailboxes.
    
- Configure departmental distribution lists.
    
- Restrict external email delivery.
    
- Validate email delivery.
    
- Establish membership management procedures.
    

## Interview Talking Point

"During my Microsoft 365 IAM homelab, I encountered a service provisioning limitation where successfully created Entra ID users were unavailable as Exchange distribution list members. I identified the licensing dependency and documented the limitation rather than creating duplicate identities or introducing unnecessary licensing costs."

## Skills Demonstrated

- Microsoft Entra ID
    
- Exchange Online administration
    
- Microsoft 365 licensing fundamentals
    
- Recipient management
    
- Identity lifecycle management
    
- Technical troubleshooting
    
- Cost-conscious infrastructure planning