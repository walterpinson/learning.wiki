# Security Admninistration
Terms used in security administration:  
- [Security Groups](#security-groups)
  - Container to group access rights
- [Access Rights](#access-rights)
  - Secured areas of the application
- [Security Levels](#security-levels)
  - User permision in secured area of the application
- [Parameters](#parameters)
  - Additional options related to secured area of the application
- [Security Roles](#security-roles)
  - Another way to group secured areas of the application
- [Users](#users)
  - Users of the application
 
## Security Groups
Security groups are containers to group access rights.  

```SQL
SELECT * FROM dbo.SecurityGroup sg
```

There are predifined security groups 
```SQL
SELECT * FROM dbo.SecurityGroup sg WHERE sg.IsDeletable = 0
```
BranchSupervisor  
DepartmentSupervisor  
Everybody  
Instructor  
Supervisor  
Unknown  

To become functional, group must be populated with [access rights](#access-rights) and assigned to [users](#users) and/or [~~security roles~~](#security-roles) (seems like roles are assigned to groups).

Access rights are associated to security groups in 
```SQL
SELECT * FROM dbo.SecurityGroup_SecurityLevel sgsl
```
In same place we also set [security levels](#security-levels)

**Questions:**  
Where are the translations for security groups?

## Access Rights
There are areas of the application that can't be accessed unless access right is associated to the user.  
By associating access right to [security groups](#security-groups) it becomes available to be associated to the user that now have access to area that access right protects.
Access right can't be directly associated to users.

**Questions:**  
Is it possible that every single view in the application is protected by access rights?

## Security Levels

## Parameters

## Security Roles

## Users

