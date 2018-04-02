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

"Everybody" group is asociated to all users (it seems that it is usually labeled as learner) and 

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

Not all security levels are applicable to all access rights, e.g.  and valid combinations are here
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

In code these are accessed through.
```CSharp
public interface IIdentity {
    bool IsAccessGrantedForAcps(string commaDelimitedACPs, bool useImpersonatorPersonSecurity = false);
    bool IsAccessGrantedForAcps(IEnumerable<string> acps, bool useImpersonatorPersonSecurity = false);
}
```
These methods are used in multiple projects and classes like  
*\Source\NET\BusinessTier\Domain\ed.Domain.OA\Partial\LearningActivity\LearningActivity.cs*  
*\Source\NET\PresentationTier\Web\ed.Web.MsMVC\Models\TrainingCatalog\TrainingCatalogStub.cs*  
*\Source\NET\BusinessTier\Domain\ed.Domain.OA\Cache\MVCMenu.cs*  
and in combination with configuration, entity statate code determines if certain actions/ui elements are available for user to see on particular entity.


**Questions:**  
SecurityGroup_SecurityParameter has all columns as SecurityGroup_SecurityLevel, is there other way to tie these together?

## Security Roles

## Users

## Code Research

### Determining if action is available
Visibility of actions/links on pages are mostly determinied through usage of `IIdentity.IsAccessGrantedForAcps` method in combination with other configuration options.
[Usages accros the app](security-research-milan-codeusage.html)  
This method has two implementations:
- [`BaseIdentity.IsAccessGrantedForAcps`](#isaccessgrantedforacps)
- `SystemUserIdentity.IsAccessGrantedForAcps` which always returns `true`

#### IsAccessGrantedForAcps
```CSharp
public virtual bool IsAccessGrantedForAcps(IEnumerable<string> acps,
                                            bool useImpersonatorPersonSecurity = false)
{
    if (acps.Any() == false)
    {
        return true;
    }

    if (useImpersonatorPersonSecurity && IsInProxySession)
    {
        // here we want to know if the 'original' user (the one that started the proxy session)
        // has the specified ACP
        return ed.Security.CacheUtil.IsPersonGrantedAccess(ImpersonatorPersonNoPN.Value, null, acps);
    }
    return ed.Security.CacheUtil.IsPersonGrantedAccess(PersonNo, ImpersonatorPersonNoPN, acps);
}
```

![GetMainMenu](images/lms.legacy.security.isaccessgrantedforacps.png)


These are methods in stack that are used to determine the result of this method:
- [`CacheUtil.IsPersonGrantedAccess`](#cacheutilispersongrantedaccess)  
- [`Cache.IsPersonGrantedAccess`](#cacheispersongrantedaccess)  
- [`BasePersonCache.IsGrantedAccess`](#basepersoncacheisgrantedaccess)  
- [`Group.IsGrantedAccess`](#groupisgrantedaccess)

##### Code Flow

###### CacheUtil.IsPersonGrantedAccess
```CSharp
public static bool IsPersonGrantedAccess(int personNo,
                                        int? impersonatorPersonNoPN, 
                                        IEnumerable<string> logicalNames)
{
    if (personNo == ed.Config.DefaultValues.SystemUserId)
    {
        return true;
    }
    return ed.Security.Cache.IsPersonGrantedAccess(personNo, impersonatorPersonNoPN, logicalNames);
}
```

###### Cache.IsPersonGrantedAccess
```CSharp
public static bool IsPersonGrantedAccess(int personNo, 
                                        int? impersonatorPersonNoPN,
                                        IEnumerable<string> logicalNames)
{
    ed.Security.Interfaces.IPersonCache personCache = GetPersonCache(personNo, impersonatorPersonNoPN);
    return personCache != null && personCache.IsGrantedAccess(logicalNames);
}
```

###### BasePersonCache.IsGrantedAccess
```CSharp
public bool IsGrantedAccess(IEnumerable<string> logicalNames)
{
    foreach (var logicalName in logicalNames)
    {
        string lowerCaseLogicalName = logicalName.ToLower();
        bool result = IsGrantedAccess(lowerCaseLogicalName);
        if (result)
        {
            return result;
        }
    }
    return false;
}

public bool IsGrantedAccess(string lowerCaseLogicalName)
{
    foreach (var group in Groups)
    {
        var outcome = group.IsGrantedAccess(lowerCaseLogicalName);
        if (outcome.Result
            && ValidateSecurityAccessRight(outcome.SecurityAccessRightNoPN.Value))
        {
            return true;
        }
    }
    return false;
}
```

###### Group.IsGrantedAccess
```CSharp
internal GrantedAccessOutcome IsGrantedAccess(string lowerCaseLogicalName)
{
    ed.Utilities.edDebug.Assert(lowerCaseLogicalName == lowerCaseLogicalName.ToLower());

    AccessRight role;
    if (AccessRightLogicalNames.TryGetValue(lowerCaseLogicalName, out role))
    {
        return GrantedAccessOutcome.CreateSuccessfulGrantedAccessOutcome(role.SecurityAccessRightNo);
    }

    Parameter parameter;
    if (ParameterLogicalNames.TryGetValue(lowerCaseLogicalName, out parameter))
    {
        return GrantedAccessOutcome.CreateSuccessfulGrantedAccessOutcome(parameter.SecurityAccessRightNo);
    }

    return GrantedAccessOutcome.CreateFailedGrantedAccessOutcome();
}
```

### Determining if menu action is available
MVCMenuItem class has IsAvailable method that is determinig if menu item is available.
This is one of the places where [`BaseIdentity.IsAccessGrantedForAcps`](#isaccessgrantedforacps) (when user is not system user) is utilized.  
![GetMainMenu](images/lms.legacy.security.getmainmenu.png)

Beside checking for [`BaseIdentity.IsAccessGrantedForAcps`](#isaccessgrantedforacps) it also checks for some specific menu names

#### MVCMenuItem.IsAvailable
```CSharp
public bool IsAvailable(Model.Interfaces.ICacheManager cacheManager,
                        bool editLevel)
{
    if (editLevel && !cacheManager.CurrentIdentity.IsAccessGrantedForAcps(ACPsForEdit, 
                                                                        useImpersonatorPersonSecurity: UseImpersonatorPersonSecurity))
    {
        return false;
    }
    if (!cacheManager.CurrentIdentity.IsAccessGrantedForAcps(ACPsForView, 
                                                            useImpersonatorPersonSecurity: UseImpersonatorPersonSecurity))
    {
        return false;
    }
    if (HideWhenInProxySession && cacheManager.CurrentIdentity.IsInProxySession)
    {
        return false;
    }
    if (RequiresEcommerce && !ed.Config.Settings.edConfiguration.eCommerceEnabled)
    {
        return false;
    }
    if (RequiresRole && !cacheManager.CurrentIdentity.HasRole)
    {
        return false;
    }
    if (RequiresSkillSoft && !ed.Config.Settings.edConfiguration.SkillSoft.IsImportationActive)
    {
        return false;
    }
    if (AvailableForSystemUser && !cacheManager.CurrentIdentity.IsSystemUser)
    {
        return false;
    }
    if (LogicalNameEnum == ed.Interfaces.Enumeration.MVCMenu.Manager_SupervisorDashboard)
    {
        if (cacheManager.EdConfiguration.AllowNewMyTeamForSupportedBrowsers)
        {
            return !IsSupportedBrowser();
        }
        return true;
    }
    if (LogicalNameEnum == ed.Interfaces.Enumeration.MVCMenu.Portal_SupervisorDashboard_Main)
    {
        if (cacheManager.EdConfiguration.AllowNewMyTeamForSupportedBrowsers)
        {
            return IsSupportedBrowser();
        }
        return false;
    }
    if (LogicalNameEnum == ed.Interfaces.Enumeration.MVCMenu.Portal_Home_ProxySetup)
    {
        return !cacheManager.CurrentIdentity.IsSystemUser
                && IsSupportedBrowser();
    }
    return true;
}
```




 




