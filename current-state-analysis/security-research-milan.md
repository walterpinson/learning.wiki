# Security Administration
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
-----------------------------------------------------------
"BranchSupervisor"
"DepartmentSupervisor"  
"Everybody"  
"Instructor"  
"Supervisor"  
"Unknown"  
```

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
```SQL
SELECT * FROM dbo.SecurityAccessRight sar
```
Currently there are 116 access rights - these are not customizable.

By associating access right to [security groups](#security-groups) it becomes available to be associated to the user that now have access to area that access right protects.
Access right can't be directly associated to users.

**Questions:**  
Is it possible that every single view in the application is protected by access rights?


## Security Levels
Security levels are more specific way to limit access to certain areas. (like you can view or you can edit)  
```SQL
SELECT * FROM dbo.SecurityLevel sl
----------------------------------
"associate"
"edit"
"manage"
"create_message"
"message"
"register"
"register_unregister"
"subject"
"translate"
"view"
"reply"
"post"
```
Items in this list are not customizable.

Not all security levels are applicable to all access rights, and valid combinations are here
```SQL
SELECT * FROM dbo.SecurityAccessRight_SecurityLevel sarsl
```

Together with [access rights](#access-rights) security levels are added to [security groups](#security-groups)  
```SQL
SELECT * FROM dbo.SecurityGroup_SecurityLevel sgsl
```

**Questions:**  
Is it possible that list of security levels contains items that are not really related?

## Parameters
Parameters are used for even more granular configuration, and they are associated to certain [security levels](#security-levels) 
```SQL
SELECT * FROM dbo.SecurityParameter sp
```

There are curently 98 parameters - these are not customizable.

Parameters are associated to security groups and are specific for security access and security level combination.
```SQL
SELECT * FROM dbo.SecurityGroup_SecurityParameter sgsp
```

**Questions:**  
SecurityGroup_SecurityParameter has all columns as SecurityGroup_SecurityLevel, is there other way to tie these together?

## Security Roles


## Users

