# Narsil — Security Groups

## Project Overview

**Environment:** Narsil Corporate IAM Lab  
**Platform:** Microsoft Entra ID  
**Group Type:** Security  
**Membership Type:** Assigned  
**Status:** Completed

## Objective

Establish departmental security groups to support centralized, group-based access management within the simulated Narsil corporate environment.

## Security Group Inventory

|Security Group|Department|Members|
|---|---|---|
|SG-NARSIL-IT|IT|3|
|SG-NARSIL-HR|Human Resources|2|
|SG-NARSIL-Finance|Finance|2|
|SG-NARSIL-Contracts|Contracts|4|
|SG-NARSIL-Executive|Executive|1|

## Configuration Standards

- Group type: Security
    
- Membership type: Assigned
    
- Microsoft Entra role assignment: Disabled
    
- Membership managed manually
    
- No additional licenses assigned
    

## Business Justification

Departmental security groups provide a scalable foundation for managing access to corporate resources.

Rather than assigning permissions individually to each employee, permissions can be assigned to security groups where supported.

## Security Considerations

- Follow the principle of least privilege.
    
- Separate departmental access boundaries.
    
- Avoid unnecessary administrative privileges.
    
- Review group membership when employees change departments.
    
- Remove access when employees leave the organization.
    
- Grant resource permissions only when supported by a business requirement.
    

## Validation

- Five departmental security groups created.
    
- Twelve simulated employee accounts organized by department.
    
- Assigned membership model implemented.
    

## Lessons Learned

Creating security groups establishes an organizational access-management structure but does not independently grant access to corporate resources.

Resource permissions must be configured separately.

## Skills Demonstrated

- Microsoft Entra ID group administration
    
- Group-based access management
    
- Identity governance fundamentals
    
- Least privilege
    
- Organizational access segmentation
    
- Manual membership management
    

## Future Improvements

- Dynamic membership rules
    
- Group ownership delegation
    
- Resource-based permission assignments
    
- Access reviews
    
- Automated identity lifecycle management