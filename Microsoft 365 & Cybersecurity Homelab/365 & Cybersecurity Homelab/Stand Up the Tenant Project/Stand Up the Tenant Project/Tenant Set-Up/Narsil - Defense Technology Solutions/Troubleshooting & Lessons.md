# Narsil — Bulk User Provisioning Troubleshooting

## Issue: CSV Bulk User Creation Failure

**Area:** Microsoft Entra ID — User Provisioning  
**Environment:** Narsil Corporate IAM Lab  
**Operation:** Bulk creation of the remaining Narsil employee accounts  
**Status:** Root cause identified

### 1. Issue Summary

While attempting to bulk-create the remaining Narsil employee accounts through Microsoft Entra ID, the CSV file appeared to upload successfully. However, the expected user accounts did not appear in the Entra user directory.

The successful CSV upload initially caused confusion because uploading the file does not necessarily mean that every user record has been successfully processed.

### 2. Troubleshooting Process

Rather than immediately uploading the CSV file again, I investigated the bulk operation results.

1. Navigated to the Microsoft Entra admin center.
    
2. Opened **Users → Bulk operations**.
    
3. Located the relevant bulk user creation operation.
    
4. Downloaded the **Bulk Operation Results** file.
    
5. Reviewed the results file to identify the errors associated with the failed user records.
    
6. Determined that the domain entered in the CSV file's domain field was incorrect.
    

### 3. Root Cause

The CSV contained an incorrect domain value in the domain field.

Because the domain information did not match the intended Microsoft Entra tenant domain, the user creation operation failed.

**Expected tenant domain:**

`brianraullab.onmicrosoft.com`

The incorrect domain value was identified by reviewing the downloaded results file rather than relying solely on the initial upload status.

### 4. Resolution

The results file provided the information necessary to identify the incorrect domain entry.

The corrective action was to update the domain field in the CSV file to use the correct tenant domain before attempting the bulk operation again.

_Final verification of the corrected import should be recorded after confirming that all intended accounts appear in Entra ID._

### 5. Technical Lessons Learned

- A successful CSV upload does not guarantee successful account provisioning.
    
- Bulk-operation results should be reviewed whenever expected accounts do not appear.
    
- The downloaded results file is an important troubleshooting resource because it provides record-level error information.
    
- Domain values in provisioning templates must match the intended tenant domain.
    
- Re-uploading a CSV without first identifying the underlying error can create unnecessary troubleshooting work and potential duplicate-account issues.
    

### 6. IAM and Professional Takeaway

This exercise provided practical experience troubleshooting identity lifecycle provisioning through Microsoft Entra ID.

It reinforced the importance of validating provisioning results, reviewing error reports, identifying root causes, and correcting source data before retrying an operation.

**Interview talking point:**

"While configuring a simulated corporate environment in Microsoft Entra ID, I encountered a failure during bulk user provisioning. Although the CSV uploaded successfully, the accounts were not created. I downloaded and reviewed the bulk-operation results file, identified an incorrect tenant domain in the CSV, and isolated the issue to the source data. This reinforced the importance of validating provisioning outcomes rather than assuming a successful file upload means successful account creation."

---

**Documentation note:** Capture a screenshot of the Bulk Operation Results page or a sanitized copy of the error report as supporting evidence. Never include temporary passwords or other credentials in the portfolio.

### 7. Final Verification and Successful Provisioning

After correcting the domain value in the CSV file, I repeated the bulk user creation operation.

**Final outcome:** Successful

- All nine remaining employee accounts were successfully provisioned.
    
- The original three manually created accounts remained in place.
    
- The Narsil directory now contains all 12 simulated employee accounts.
    
- The incorrect domain issue was resolved.
    
- The final provisioning outcome was verified in Microsoft Entra ID.
    

**Final Account Count:**

|Provisioning Method|Accounts|
|---|---|
|Manual provisioning|3|
|CSV bulk provisioning|9|
|**Total Narsil employees**|**12**|

**Final Status:** Successfully completed.

### 8. Key Skills Demonstrated

- Microsoft Entra ID user provisioning
    
- CSV-based bulk account creation
    
- Bulk-operation result analysis
    
- Provisioning error troubleshooting
    
- Domain validation
    
- Root-cause identification
    
- Account provisioning verification
    

**Portfolio takeaway:**

"Successfully provisioned a 12-user simulated corporate directory using a combination of manual and CSV-based bulk provisioning. Identified and resolved a tenant-domain mismatch through Entra ID bulk-operation result analysis, then verified successful account creation."