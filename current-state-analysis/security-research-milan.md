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

##### Usages accros the app
<html>
  <style type="text/css">html,body,ul{color:#000;background-color:#fff;margin:0;padding:0}ul{list-style-type:none;}ul ul{padding-left:16px}.t0{font-weight:bold;}.t1{color:#ee82ee;}.t2{color:#00bfff;}.t3{color:#d3d3d3;}.i0{display:inline-block;vertical-align:text-bottom;margin-right:2px;background:url('data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABAAAAAQCAYAAAAf8/9hAAAAAXNSR0IArs4c6QAAAARnQU1BAACxjwv8YQUAAAAJcEhZcwAADsMAAA7DAcdvqGQAAAG3SURBVDhPY6AUMEJpDKCiomIBpLr////PA6Qr7969uwMsgQYwDFBWVlZhZGRs5ucSjvAyiGbgYOVi2Hp+McPLj0/2MDExld6+ffsCVCkYwA2Ql5cXYGVlreZk48510g5it9XwYWBlZgPL/fv/j+H03X0M2y8s/fP5x4clv3//rnz48OELkBzcAKCT3wvzigvke3QzcLPzQkVRwe+/vxim7qpmePz2zo87d+5wgsSYwDIQIADSOHV3FcOFh0egQghw+8UloFw1w88/30FcDrAgECC74H9vzHqGOy8vM6w6MZWBh4OfwdsglgHoJYatFxYzPPvwgCHQOJlBT86aoXhJIAPQBWC9GAbAwNn7Bxg2nZvP8PffHwZXnTAGe01/qAwDcQbgA8gGIIcBWQBuADDB/Dl8Yws4pHEBUHSeubcfyoMAZijNICQktPzGs3NSFx8e1eLh4GOQFJCHykDAjWfnGRYd7mE4fnvnAWBCC3z37h1qOoABJSUlG6CCbjkRVQtfo3hwLGw6u4Dh1vOLN4DipUC/b4EqBQMMA2AAaFAEMOk2A5mgvNAoLS095+DBg3/AkoMIMDAAAMkUoKAB12c9AAAAAElFTkSuQmCC') no-repeat;width:16px;height:16px;background-size: 16px 16px;}.i1{display:inline-block;vertical-align:text-bottom;margin-right:2px;background:url('data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABAAAAAQCAYAAAAf8/9hAAAAAXNSR0IArs4c6QAAAARnQU1BAACxjwv8YQUAAAAJcEhZcwAADsMAAA7DAcdvqGQAAAHWSURBVDhPY2QAAi0tLZ5fv361A5kOQKwDxFeA+AQQN965c+cJkMYJGEGa//z+c8ZD2U/dSsaOQY5fkeHJp0cMp58fZ9h4cxXDv///GP7//3/jz58/jg8fPnwB1QcHjCoqKpO9VAJybr69xnD3/S2oMAODCKcog4uSF8Mt9ssMIiIiDDt37sRqCBMQO4BsBmm2kLFlmOQ+j6HPbRbDm++vGRzkXRlu3LjBEBUVxeDu7q7BwsKyX15eXgKiFQJABuiAnA0CgerhDHk7k8C2a4roMPz484Ph27dvYDlchoAMePDo430wZ9/9HQxzfVaC2elGBQwrri1kYGQEhzMYIBsCFQKHwfoQzeiAAw92gZ2NDoCKoSwGhjlz5oDphIQEBmDsgE1mAYbwxH0PdgQUmVeDYwAZxG0MhLJwA7ApqqqqCUCD5oNF0AAhFzABA4Tj379/5mAZLAAYdWCMCzABbaiX1pPOCJsexpC0JgkqzABnw2hchoBiIcAwzJDhxq4bDPNC5oEF0TUjG4wOmIDRpCGuKc5w99BdqBAD3CB0GhsAp4N3D94xSGgjEhhJLgCG/o5LGy4xWCZbwhXicgEo9EEYGTACY0GAlZV1OZDtARHCDmDRhgoYGABcRsM5AMfizAAAAABJRU5ErkJggg==') no-repeat;width:16px;height:16px;background-size: 16px 15.9999990463257px;}.i2{display:inline-block;vertical-align:text-bottom;margin-right:2px;background:url('data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABAAAAAQCAYAAAAf8/9hAAAAAXNSR0IArs4c6QAAAARnQU1BAACxjwv8YQUAAAAJcEhZcwAADsMAAA7DAcdvqGQAAAE5SURBVDhPlZM7boNAEIaHl2TJJa0rQJDCRXpuQI1QWouamiJIVDScAKxItFyEwnIO4IKOG1BQYB5hNsTGeCHJ1+0s+/2zDxiYoKrqS9u27wzDvA7D/Xd1mTzPmZtAkqS3zWbzYVnWVtM02O124wydw+FwF2Ayz/Ofvu9vL5cLZFkGRVGQD2kcj8ebgMUCto3JuDhN09XFc4gA94xtYzJyvV6haRro+56M1yCCgT3ueZps2zZwHAdd140VOj+CJ3RdhyAIQJbl1W4WBYgoiuC6LpimSQS0blYFCMuyYBgGOI6Dhz1W7/wqQE6nE7k6lM1ZFVRVBVEUQRzHUNc1OdQ5iwJ8E57nwfl8huGR4VWPM48sCsIwhLIsqalTqAJBEEgqbc9zSF+KovRJkpDCX3n4mVBAqv8kz3PmC3n1duTgiC/CAAAAAElFTkSuQmCC') no-repeat;width:16px;height:16px;background-size: 16px 16px;}.i3{display:inline-block;vertical-align:text-bottom;margin-right:2px;background:url('data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABAAAAAQCAYAAAAf8/9hAAAAAXNSR0IArs4c6QAAAARnQU1BAACxjwv8YQUAAAAJcEhZcwAADsMAAA7DAcdvqGQAAAGNSURBVDhPY2RAA1paWjy/fv3a/v//f5E/f/44Pnz48AVUCitAMQCmOcxS1AbEX3ns1Q1ChjBDaRTNeV7SDOaqfAxff/wTuf70uw8fH9/ajx8/foEqRQFgA9A1wwA2Q0Bqubi4hGAGMuHSDAOSgmwMjIyMAuzs7AIwtSwsLPvl5eUlQPKMKioqh3FpXn38NcPEbU+hPAgAqgXTwPC5BwwfaxZQaINsQQcgzaFAxSAMA5OAhiFZpAQ0ZD8zyG+n7n7x4eNkEdGW5QbLwGyet/8FQ5KTBINN7QWGLz/+ImtmePTmJ8PJO5//MIGiCBRVE7Y+uQHSCNX8gomJSROqFgyQXYmkxhGeDkCBAgocUICBJG7dunUDGD7/jzQbgF0A9OqNAm8ZDZBaoOY/UDVHmMC6gQDmEphmqDAcAA3WAHnr+ftfoIBk+fv370KQpRhJGRnAXAADyIEIYoNSKkEDoExw9CEHIjwcoHys4M6dO4y/f/+WBPmfYCDiA7AARgpEsGZQWBFlAAhgiyUGBgYGACBF9AP3OD4jAAAAAElFTkSuQmCC') no-repeat;width:16px;height:16px;background-size: 16px 16px;}.i4{display:inline-block;vertical-align:text-bottom;margin-right:2px;background:url('data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABAAAAAQCAYAAAAf8/9hAAAAAXNSR0IArs4c6QAAAARnQU1BAACxjwv8YQUAAAAJcEhZcwAADsMAAA7DAcdvqGQAAABrSURBVDhPY6AUMEJpBhUVlf9QJlHgzp07YL0oBgTOuA3l4QfrM1ThBjCBRSgALFAaDjbnaEJZ2IHvlOtQFgRQ7AKsBoBsgdkEY6PbDAMYXgABZG8Q8tKoC6gQjRQnZRQDoEyiAMwACgEDAwAbgTqZcwmBdgAAAABJRU5ErkJggg==') no-repeat;width:16px;height:16px;background-size: 16px 16px;}.i5{display:inline-block;vertical-align:text-bottom;margin-right:2px;background:url('data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABAAAAAQCAYAAAAf8/9hAAAAAXNSR0IArs4c6QAAAARnQU1BAACxjwv8YQUAAAAJcEhZcwAADsMAAA7DAcdvqGQAAAGLSURBVDhPY2SAAhUVlf9QJsOdO3fg4oQAE0gjTPORek2wILIYIcAEImAaYQCdjw8wotsOAjaN18E0MV5BcYFD620wjWwY0AIZIJ4PxOvV1NQ0oMJwgNcF////7+Dg4Cjw9PTk4OLiYli/fv2fb9++zfnz50/jw4cPX4DUgA0AaQZpQqft7OwYgoKCGPj5+cEGAjUzbN68mWHPnj1ffv/+3Xv37t0GsBdgNsIAjC8qKsoAshkGgK4Bi3Fzc/MwMjLWg8SwpgMQKC8vZ5g3bx6Y7e/vDzZo1apVYFfExMQwTJs2DRzIWEMZZNj8+fPB7GPHjjGsWLGCAehvBj8/PwYPDw+weGJiInEG4AIwA8BhgA2AnIoLAAMQymJgYIbSKEBQUFDgwIEDhsCAYlFQUGBgZoYo+/fvH8Phw4cZJk6c+Ofnz5+L3r17txFnSlNWVlYBGtAMNCwiODiYgZOTk2H16tUML1682AEUr7x9+/YFkDqCSVVJScmEiYmpG5ioBIB0KVDjHqgUNQADAwBC96ZDaWhX6gAAAABJRU5ErkJggg==') no-repeat;width:16px;height:16px;background-size: 16px 16px;}.i6{display:inline-block;vertical-align:text-bottom;margin-right:2px;background:url('data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABAAAAAQCAYAAAAf8/9hAAAAAXNSR0IArs4c6QAAAARnQU1BAACxjwv8YQUAAAAJcEhZcwAADsMAAA7DAcdvqGQAAAFPSURBVDhPY2RAAmpqahp///6tZmRkNABydSCiuMGdO3cY4QYoKSlFcHBwzAkLC+NWV1dnkJGRgcpgB4mJiQgDQDazsLCcqa+v575x4wbD0aNHGR49egRWiA3Mnj0bbgATSADkbJDNIM3Lly/HqxkdgA0A+RnkbJDNpAKwAUCgA/IzPpv//PkDcinD////oSIQADOAKKAfVMbw798/hidPnkBFCBgAshWGQUDDLYXBKm0SQ3tnN5gPAixQGieImHkbyoIAWSMPBg4+EYYj07MYVFVVE0jyAgyIqpgwWKdPBoXHfLIM+PziHsOpxdUgAxoJemFFuiqUBfHO6ztnGI7NzGH4/uktw927dxvwugCYOuEYBB6f28FwYEICQ056EpgPAiR54disPAaGf38YtLS0oCLARAgiVFRU/s+fPx8sQCxAyUwgA8CiJII7d+4wAgDVToBgKj6sCAAAAABJRU5ErkJggg==') no-repeat;width:16px;height:16px;background-size: 16px 16px;}</style>
  <body>
    <ul>
      <li>
        <span class="t0">Search Target</span>
      </li>
      <ul>
        <li>
          <i class="i0" tooltip="public abstract method"></i>
          <span>IIdentity.IsAccessGrantedForAcps(string commaDelimitedACPs, bool useImpersonatorPersonSecurity):</span>
          <span class="t1">bool</span>
        </li>
      </ul>
    </ul>
    <ul>
      <li>
        <span class="t0">Displaying 171 of 206 found usages in solution</span>
      </li>
      <ul>
        <li>
          <i class="i1"></i>
          <span>&lt;PresentationTier&gt;\&lt;Web&gt;\&lt;EdNet&gt;\Areas\m\Views\Home\Index.cshtml</span>
        </li>
        <ul>
          <li>
            <i class="i2" tooltip="Invocation"></i>
            <span class="t2">(48,51) </span>
            <span>@if (CacheManager.CurrentIdentity.</span>
            <span class="t0">IsAccessGrantedForAcps</span>
            <span>("portal_my_training_view"))</span>
          </li>
        </ul>
      </ul>
      <ul>
        <li>
          <i class="i1"></i>
          <span>&lt;PresentationTier&gt;\&lt;Web&gt;\&lt;EdNet&gt;\Areas\m\Views\Trainings\Index.cshtml</span>
        </li>
        <ul>
          <li>
            <i class="i2" tooltip="Invocation"></i>
            <span class="t2">(7,35) </span>
            <span>@if (CacheManager.CurrentIdentity.</span>
            <span class="t0">IsAccessGrantedForAcps</span>
            <span>("portal_my_training_view_show_my_history"))</span>
          </li>
        </ul>
      </ul>
      <ul>
        <li>
          <i class="i1"></i>
          <span>&lt;PresentationTier&gt;\&lt;Web&gt;\&lt;EdNet&gt;\Areas\TMRegisterForManager\Views\SupervisorDashboard\SchedulesForUser\Index.cshtml</span>
        </li>
        <ul>
          <li>
            <i class="i2" tooltip="Invocation"></i>
            <span class="t2">(6,79) </span>
            <span>@if (CacheManager.CurrentIdentity.</span>
            <span class="t0">IsAccessGrantedForAcps</span>
            <span>("training_user_registration_register_training_waitinglist") &amp;&amp;</span>
          </li>
        </ul>
      </ul>
      <ul>
        <li>
          <i class="i1"></i>
          <span>&lt;PresentationTier&gt;\&lt;Web&gt;\&lt;EdNet&gt;\Areas\TMTrainingCatalogForManager\Views\SupervisorDashboard\SchedulesForUser\Index.cshtml</span>
        </li>
        <ul>
          <li>
            <i class="i2" tooltip="Invocation"></i>
            <span class="t2">(6,79) </span>
            <span>@if (CacheManager.CurrentIdentity.</span>
            <span class="t0">IsAccessGrantedForAcps</span>
            <span>("training_user_registration_register_training_waitinglist") &amp;&amp;</span>
          </li>
        </ul>
      </ul>
      <ul>
        <li>
          <i class="i1"></i>
          <span>&lt;PresentationTier&gt;\&lt;Web&gt;\&lt;EdNet&gt;\Areas\TrainingCatalogPopup\Views\TrainingCatalog\TrainingSelectionPopup.cshtml</span>
        </li>
        <ul>
          <li>
            <i class="i2" tooltip="Invocation"></i>
            <span class="t2">(34,46) </span>
            <span>if (CacheManager.CurrentIdentity.</span>
            <span class="t0">IsAccessGrantedForAcps</span>
            <span>(item.securityAccessRight))</span>
          </li>
        </ul>
      </ul>
      <ul>
        <li>
          <i class="i1"></i>
          <span>&lt;PresentationTier&gt;\&lt;Web&gt;\&lt;EdNet&gt;\Views\Home\Schedules\Index.cshtml</span>
        </li>
        <ul>
          <li>
            <i class="i2" tooltip="Invocation"></i>
            <span class="t2">(71,38) </span>
            <span>if (CacheManager.CurrentIdentity.</span>
            <span class="t0">IsAccessGrantedForAcps</span>
            <span>("training_schedule_view,training_user_registration_view,training_waiting_list_view,training_supervision_by_schedule_view"))</span>
          </li>
        </ul>
      </ul>
      <ul>
        <li>
          <i class="i1"></i>
          <span>&lt;PresentationTier&gt;\&lt;Web&gt;\&lt;EdNet&gt;\Views\Shared\LoginBox.cshtml</span>
        </li>
        <ul>
          <li>
            <i class="i2" tooltip="Invocation"></i>
            <span class="t2">(42,50) </span>
            <span>if (CacheManager.CurrentIdentity.</span>
            <span class="t0">IsAccessGrantedForAcps</span>
            <span>("portal_new_user_edit") &amp;&amp;</span>
          </li>
        </ul>
        <ul>
          <li>
            <i class="i2" tooltip="Invocation"></i>
            <span class="t2">(49,50) </span>
            <span>if (CacheManager.CurrentIdentity.</span>
            <span class="t0">IsAccessGrantedForAcps</span>
            <span>("portal_forgot_password_view"))</span>
          </li>
        </ul>
      </ul>
      <ul>
        <li>
          <i class="i1"></i>
          <span>&lt;PresentationTier&gt;\&lt;Web&gt;\&lt;EdNet&gt;\Views\Shared\TopLinks.cshtml</span>
        </li>
        <ul>
          <li>
            <i class="i2" tooltip="Invocation"></i>
            <span class="t2">(73,43) </span>
            <span>@if (CacheManager.CurrentIdentity.</span>
            <span class="t0">IsAccessGrantedForAcps</span>
            <span>("portal_help_view") &amp;&amp; !string.IsNullOrEmpty(ViewBag.HelpFileUrl))</span>
          </li>
        </ul>
      </ul>
      <ul>
        <li>
          <i class="i1"></i>
          <span>&lt;PresentationTier&gt;\&lt;Web&gt;\&lt;EdNet&gt;\Views\Shared\TopLinksDropdown.cshtml</span>
        </li>
        <ul>
          <li>
            <i class="i2" tooltip="Invocation"></i>
            <span class="t2">(73,47) </span>
            <span>@if (CacheManager.CurrentIdentity.</span>
            <span class="t0">IsAccessGrantedForAcps</span>
            <span>("portal_help_view") &amp;&amp; !string.IsNullOrEmpty(ViewBag.HelpFileUrl))</span>
          </li>
        </ul>
      </ul>
      <ul>
        <li>
          <i class="i1"></i>
          <span>&lt;PresentationTier&gt;\&lt;Web&gt;\&lt;EdNet&gt;\Views\SupervisorDashboard\Shared\SupervisorDashboard\RegistrationApproval\RegistrationApproval.cshtml</span>
        </li>
        <ul>
          <li>
            <i class="i2" tooltip="Invocation"></i>
            <span class="t2">(37,46) </span>
            <span>if (CacheManager.CurrentIdentity.</span>
            <span class="t0">IsAccessGrantedForAcps</span>
            <span>("training_registration_approval_manage"))</span>
          </li>
        </ul>
        <ul>
          <li>
            <i class="i2" tooltip="Invocation"></i>
            <span class="t2">(87,42) </span>
            <span>if (CacheManager.CurrentIdentity.</span>
            <span class="t0">IsAccessGrantedForAcps</span>
            <span>("training_registration_approval_manage"))</span>
          </li>
        </ul>
      </ul>
      <ul>
        <li>
          <i class="i1"></i>
          <span>&lt;PresentationTier&gt;\&lt;Web&gt;\&lt;EdNet&gt;\Views\SupervisorDashboard\Shared\SupervisorDashboard\RegistrationDetails\RegistrationDetails.cshtml</span>
        </li>
        <ul>
          <li>
            <i class="i2" tooltip="Invocation"></i>
            <span class="t2">(26,103) </span>
            <span>else if (!Model.IsWaitingForApproval &amp;&amp; Model.HasRegistration &amp;&amp; CacheManager.CurrentIdentity.</span>
            <span class="t0">IsAccessGrantedForAcps</span>
            <span>("training_user_registration_register_unregister"))</span>
          </li>
        </ul>
      </ul>
      <ul>
        <li>
          <i class="i1"></i>
          <span>&lt;PresentationTier&gt;\&lt;Web&gt;\&lt;EdNet&gt;\Views\SupervisorDashboard\Shared\SupervisorDashboard\ScheduledTraining\ScheduledTraining.cshtml</span>
        </li>
        <ul>
          <li>
            <i class="i2" tooltip="Invocation"></i>
            <span class="t2">(4,35) </span>
            <span>@if (CacheManager.CurrentIdentity.</span>
            <span class="t0">IsAccessGrantedForAcps</span>
            <span>("user_user_view,training_waiting_list_view"))</span>
          </li>
        </ul>
      </ul>
      <ul>
        <li>
          <i class="i1"></i>
          <span>&lt;PresentationTier&gt;\&lt;Web&gt;\&lt;EdNet&gt;\Views\SupervisorDashboard\Shared\SupervisorDashboard\SchedulesForUser\SchedulesForUser.cshtml</span>
        </li>
        <ul>
          <li>
            <i class="i2" tooltip="Invocation"></i>
            <span class="t2">(6,35) </span>
            <span>@if (CacheManager.CurrentIdentity.</span>
            <span class="t0">IsAccessGrantedForAcps</span>
            <span>("training_user_registration_register_training_waitinglist") &amp;&amp;</span>
          </li>
        </ul>
      </ul>
      <ul>
        <li>
          <i class="i1"></i>
          <span>&lt;PresentationTier&gt;\&lt;Web&gt;\&lt;EdNet&gt;\Views\SupervisorDashboard\Shared\SupervisorDashboard\UsersInWaitingList\UsersInWaitingList.cshtml</span>
        </li>
        <ul>
          <li>
            <i class="i2" tooltip="Invocation"></i>
            <span class="t2">(11,47) </span>
            <span>@if (CacheManager.CurrentIdentity.</span>
            <span class="t0">IsAccessGrantedForAcps</span>
            <span>("user_user_view,training_waiting_list_view"))</span>
          </li>
        </ul>
        <ul>
          <li>
            <i class="i2" tooltip="Invocation"></i>
            <span class="t2">(74,38) </span>
            <span>if (CacheManager.CurrentIdentity.</span>
            <span class="t0">IsAccessGrantedForAcps</span>
            <span>("training_user_registration_register_training_waitinglist"))</span>
          </li>
        </ul>
      </ul>
      <ul>
        <li>
          <i class="i1"></i>
          <span>&lt;PresentationTier&gt;\&lt;Web&gt;\&lt;EdNet&gt;\Views\SupervisorDashboard\Shared\SupervisorDashboard\UsersWithMandatoryTrainingCompletion\Index.cshtml</span>
        </li>
        <ul>
          <li>
            <i class="i2" tooltip="Invocation"></i>
            <span class="t2">(11,47) </span>
            <span>@if (CacheManager.CurrentIdentity.</span>
            <span class="t0">IsAccessGrantedForAcps</span>
            <span>("user_user_view"))</span>
          </li>
        </ul>
      </ul>
      <ul>
        <li>
          <i class="i1"></i>
          <span>&lt;PresentationTier&gt;\&lt;Web&gt;\&lt;EdNet&gt;\Views\TrainingCatalog\Shared\TrainingCatalog\ScheduleList\ScheduleList.cshtml</span>
        </li>
        <ul>
          <li>
            <i class="i2" tooltip="Invocation"></i>
            <span class="t2">(96,38) </span>
            <span>if (CacheManager.CurrentIdentity.</span>
            <span class="t0">IsAccessGrantedForAcps</span>
            <span>("portal_training_catalog_register_training_plan"))</span>
          </li>
        </ul>
        <ul>
          <li>
            <i class="i2" tooltip="Invocation"></i>
            <span class="t2">(137,38) </span>
            <span>if (CacheManager.CurrentIdentity.</span>
            <span class="t0">IsAccessGrantedForAcps</span>
            <span>("portal_training_catalog_register_training_waitinglist") &amp;&amp; Model.IsWaitingListEnabled)</span>
          </li>
        </ul>
      </ul>
      <ul>
        <li>
          <i class="i1"></i>
          <span>&lt;PresentationTier&gt;\&lt;Web&gt;\&lt;EdNet&gt;\Views\Trainings\Shared\Feedback\Feedback.cshtml</span>
        </li>
        <ul>
          <li>
            <i class="i2" tooltip="Invocation"></i>
            <span class="t2">(7,46) </span>
            <span>if (CacheManager.CurrentIdentity.</span>
            <span class="t0">IsAccessGrantedForAcps</span>
            <span>("portal_community_reply"))</span>
          </li>
        </ul>
        <ul>
          <li>
            <i class="i2" tooltip="Invocation"></i>
            <span class="t2">(33,46) </span>
            <span>if (CacheManager.CurrentIdentity.</span>
            <span class="t0">IsAccessGrantedForAcps</span>
            <span>("portal_my_training_view_rating"))</span>
          </li>
        </ul>
        <ul>
          <li>
            <i class="i2" tooltip="Invocation"></i>
            <span class="t2">(55,46) </span>
            <span>if (CacheManager.CurrentIdentity.</span>
            <span class="t0">IsAccessGrantedForAcps</span>
            <span>("portal_my_training_view_surveys"))</span>
          </li>
        </ul>
      </ul>
      <ul>
        <li>
          <i class="i1"></i>
          <span>&lt;PresentationTier&gt;\&lt;Web&gt;\&lt;EdNet&gt;\Views\Trainings\Trainings\Index.cshtml</span>
        </li>
        <ul>
          <li>
            <i class="i2" tooltip="Invocation"></i>
            <span class="t2">(28,35) </span>
            <span>@if (CacheManager.CurrentIdentity.</span>
            <span class="t0">IsAccessGrantedForAcps</span>
            <span>("portal_my_training_view_show_waiting_for_approval")</span>
          </li>
        </ul>
        <ul>
          <li>
            <i class="i2" tooltip="Invocation"></i>
            <span class="t2">(42,38) </span>
            <span>if (CacheManager.CurrentIdentity.</span>
            <span class="t0">IsAccessGrantedForAcps</span>
            <span>("portal_training_catalog_view"))</span>
          </li>
        </ul>
        <ul>
          <li>
            <i class="i2" tooltip="Invocation"></i>
            <span class="t2">(55,35) </span>
            <span>@if (CacheManager.CurrentIdentity.</span>
            <span class="t0">IsAccessGrantedForAcps</span>
            <span>("portal_my_training_view_show_my_history")</span>
          </li>
        </ul>
        <ul>
          <li>
            <i class="i2" tooltip="Invocation"></i>
            <span class="t2">(85,46) </span>
            <span>if (CacheManager.CurrentIdentity.</span>
            <span class="t0">IsAccessGrantedForAcps</span>
            <span>("portal_training_catalog_view"))</span>
          </li>
        </ul>
        <ul>
          <li>
            <i class="i2" tooltip="Invocation"></i>
            <span class="t2">(89,46) </span>
            <span>if (CacheManager.CurrentIdentity.</span>
            <span class="t0">IsAccessGrantedForAcps</span>
            <span>("portal_training_catalog_training_request"))</span>
          </li>
        </ul>
      </ul>
      <ul>
        <li>
          <i class="i3" tooltip="public class"></i>
          <span class="t3">ed.Domain.Assessments.</span>
          <span>PersonSkillRecord</span>
        </li>
        <ul>
          <li>
            <i class="i4" tooltip="private property"></i>
            <span>HasSkillCertificationUserManageACP:</span>
            <span class="t1">bool</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(1472,59) </span>
              <span>get { return MainCacheManager.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("skill_certification_user_manage"); }</span>
            </li>
          </ul>
        </ul>
        <ul>
          <li>
            <i class="i4" tooltip="public property"></i>
            <span>IsCustomStatusRowVisible:</span>
            <span class="t1">bool</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(1460,61) </span>
              <span>&amp;&amp; MainCacheManager.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("skill_certification_manage_view_custom_certification_status");</span>
            </li>
          </ul>
        </ul>
      </ul>
      <ul>
        <li>
          <i class="i3" tooltip="public class"></i>
          <span class="t3">ed.Domain.Coordination.</span>
          <span>SkillStateMachine</span>
        </li>
        <ul>
          <li>
            <i class="i0" tooltip="protected override method"></i>
            <span>PostProcess():</span>
            <span class="t1">void</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(61,76) </span>
              <span>&amp;&amp; _personSkillRecord.MainCacheManager.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("skill_certification_user_manage_reinstate_action")</span>
            </li>
          </ul>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(72,104) </span>
              <span>&amp;&amp; _personSkillRecord.MainCacheManager.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("skill_certification_user_manage_allow_change_of_renewal_date")</span>
            </li>
          </ul>
        </ul>
      </ul>
      <ul>
        <li>
          <i class="i3" tooltip="public class"></i>
          <span class="t3">ed.Domain.OA.</span>
          <span>CurrentIdentityPossibleActionsInPortal</span>
        </li>
        <ul>
          <li>
            <i class="i5" tooltip="public constructor"></i>
            <span>CurrentIdentityPossibleActionsInPortal(Schedule schedule, int? registrationNoPN)</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(14,82) </span>
              <span>IsAccessGrantedForportal_training_catalog_register = CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("portal_training_catalog_register");</span>
            </li>
          </ul>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(15,93) </span>
              <span>IsAccessGrantedForportal_training_catalog_register_unregister = CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("portal_training_catalog_register_unregister");</span>
            </li>
          </ul>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(16,84) </span>
              <span>IsAccessGrantedForSelfassign_Waitinglist_To_Schedule = CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("portal_training_catalog_register_schedule_waitinglist");</span>
            </li>
          </ul>
        </ul>
      </ul>
      <ul>
        <li>
          <i class="i3" tooltip="public class"></i>
          <span class="t3">ed.Domain.OA.</span>
          <span>DiscussionGroupItem</span>
        </li>
        <ul>
          <li>
            <i class="i4" tooltip="public virtual property"></i>
            <span>CanBeDeletedByCurrentIdentity:</span>
            <span class="t1">bool</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(127,57) </span>
              <span>return CacheManager.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("portal_community_reply");</span>
            </li>
          </ul>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(130,53) </span>
              <span>return CacheManager.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("portal_community_manage");</span>
            </li>
          </ul>
        </ul>
      </ul>
      <ul>
        <li>
          <i class="i3" tooltip="public abstract class"></i>
          <span class="t3">ed.Domain.OA.</span>
          <span>LearningActivity</span>
        </li>
        <ul>
          <li>
            <i class="i4" tooltip="public property"></i>
            <span>CanBeCheckedoutByCurrentIdentity:</span>
            <span class="t1">bool</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(1780,53) </span>
              <span>CacheManager.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("training_training_edit") &amp;&amp;</span>
            </li>
          </ul>
        </ul>
      </ul>
      <ul>
        <li>
          <i class="i3" tooltip="public class"></i>
          <span class="t3">ed.Domain.OA.</span>
          <span>OrganizationalUnitSetting</span>
        </li>
        <ul>
          <li>
            <i class="i4" tooltip="public property"></i>
            <span>HasAssociateAcp:</span>
            <span class="t1">bool</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(67,81) </span>
              <span>public bool HasAssociateAcp { get { return CacheManager.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>(AccessRightLogicalNamePN + ACPSuffix_associate); } }</span>
            </li>
          </ul>
        </ul>
        <ul>
          <li>
            <i class="i4" tooltip="public property"></i>
            <span>HasModifyAcp:</span>
            <span class="t1">bool</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(68,78) </span>
              <span>public bool HasModifyAcp { get { return CacheManager.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>(AccessRightLogicalNamePN + ACPSuffix_manage); } }</span>
            </li>
          </ul>
        </ul>
        <ul>
          <li>
            <i class="i4" tooltip="public property"></i>
            <span>HasTranslateAcp:</span>
            <span class="t1">bool</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(66,81) </span>
              <span>public bool HasTranslateAcp { get { return CacheManager.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>(AccessRightLogicalNamePN + ACPSuffix_translate); } }</span>
            </li>
          </ul>
        </ul>
        <ul>
          <li>
            <i class="i4" tooltip="public property"></i>
            <span>HasViewAcp:</span>
            <span class="t1">bool</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(65,76) </span>
              <span>public bool HasViewAcp { get { return CacheManager.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>(AccessRightLogicalNamePN + ACPSuffix_view); } }</span>
            </li>
          </ul>
        </ul>
      </ul>
      <ul>
        <li>
          <i class="i3" tooltip="public class"></i>
          <span class="t3">ed.Domain.OA.</span>
          <span>Person</span>
        </li>
        <ul>
          <li>
            <i class="i4" tooltip="public property"></i>
            <span>ModificationAllowedOnUsersWhoCanProxyAssociation:</span>
            <span class="t1">bool</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(1569,94) </span>
              <span>return (CurrentIdentity.PersonNo == PersonNo &amp;&amp; CacheManager.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("user_login_proxies_edit")) ||</span>
            </li>
          </ul>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(1570,50) </span>
              <span>CacheManager.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("user_login_proxies_manage");</span>
            </li>
          </ul>
        </ul>
      </ul>
      <ul>
        <li>
          <i class="i3" tooltip="public class"></i>
          <span class="t3">ed.Domain.OA.</span>
          <span>PortalQuickLink</span>
        </li>
        <ul>
          <li>
            <i class="i4" tooltip="public property"></i>
            <span>CanAccessResource:</span>
            <span class="t1">bool</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(53,53) </span>
              <span>return CacheManager.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("training_resource_view") &amp;&amp;</span>
            </li>
          </ul>
        </ul>
      </ul>
      <ul>
        <li>
          <i class="i3" tooltip="public static class"></i>
          <span class="t3">ed.Domain.OA.Queries.</span>
          <span>Organizations</span>
        </li>
        <ul>
          <li>
            <i class="i0" tooltip="internal static method"></i>
            <span>GetFilteredOrganizations(ICacheManager cacheManager, string filterContextName, ListSortDirection listSortDirection, string sortExpression, int pageNo, int pageSize):</span>
            <span class="t1">IDocument</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(21,47) </span>
              <span>if (!cacheManager.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("user_organization_view_see_all"))</span>
            </li>
          </ul>
        </ul>
      </ul>
      <ul>
        <li>
          <i class="i3" tooltip="public static class"></i>
          <span class="t3">ed.Domain.OA.Queries.</span>
          <span>Persons</span>
        </li>
        <ul>
          <li>
            <i class="i0" tooltip="public static method"></i>
            <span>GetImpersonatorPersonList(ICacheManager cacheManager, int pageNumber, int pageSize, string quickSearchText):</span>
            <span class="t1">DocumentWithServerSidePaging&lt;Person&gt;</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(359,63) </span>
              <span>canSeeEveryOne = cacheManager.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("portal_login_proxies_view_everyone", useImpersonatorPersonSecurity: true);</span>
            </li>
          </ul>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(365,63) </span>
              <span>canSeeEveryOne = cacheManager.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("portal_login_proxies_view_everyone");</span>
            </li>
          </ul>
        </ul>
      </ul>
      <ul>
        <li>
          <i class="i3" tooltip="public static class"></i>
          <span class="t3">ed.Domain.OA.Queries.</span>
          <span>Registrations</span>
        </li>
        <ul>
          <li>
            <i class="i0" tooltip="public static method"></i>
            <span>IsAccessGrantedForPreview(ICacheManager cacheManager, int learningActivityNo):</span>
            <span class="t1">bool</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(34,46) </span>
              <span>if (cacheManager.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("training_training_view"))</span>
            </li>
          </ul>
        </ul>
      </ul>
      <ul>
        <li>
          <i class="i3" tooltip="public class"></i>
          <span class="t3">ed.Domain.OA.</span>
          <span>Registration</span>
        </li>
        <ul>
          <li>
            <i class="i4" tooltip="public property"></i>
            <span>CanBeApprovedFromRegistrationApprovalPage:</span>
            <span class="t1">bool</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(1456,37) </span>
              <span>if (CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("training_registration_approval_manage_allow_approve_all_users"))</span>
            </li>
          </ul>
        </ul>
        <ul>
          <li>
            <i class="i4" tooltip="public property"></i>
            <span>CanBeApprovedFromTrainingRequestPage:</span>
            <span class="t1">bool</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(1469,37) </span>
              <span>if (CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("training_training_request_manage_allow_approve_all_users"))</span>
            </li>
          </ul>
        </ul>
        <ul>
          <li>
            <i class="i4" tooltip="public property"></i>
            <span>CanBeUnregistered:</span>
            <span class="t1">bool</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(1260,53) </span>
              <span>return CacheManager.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("training_user_registration_register_allow_unregister_autoenrollment_schedule")</span>
            </li>
          </ul>
        </ul>
      </ul>
      <ul>
        <li>
          <i class="i3" tooltip="public class"></i>
          <span class="t3">ed.Domain.OA.</span>
          <span>Schedule</span>
        </li>
        <ul>
          <li>
            <i class="i0" tooltip="private method"></i>
            <span>UnregisterUser(Registration registration, bool dissociateFromAllPeriods, IList&lt;Period&gt; selectedPeriods):</span>
            <span class="t1">IOutcome</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(1338,99) </span>
              <span>if (registration.IsUserAssociatedToTheAutoenrollment &amp;&amp; !CacheManager.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("training_user_registration_register_allow_unregister_autoenrollment_schedule"))</span>
            </li>
          </ul>
        </ul>
      </ul>
      <ul>
        <li>
          <i class="i3" tooltip="public class"></i>
          <span class="t3">ed.Domain.OA.Security.</span>
          <span>SecurityGuard</span>
        </li>
        <ul>
          <li>
            <i class="i0" tooltip="public static method"></i>
            <span>CanOpenTheProxyWindow(ICacheManager cacheManager):</span>
            <span class="t1">bool</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(193,47) </span>
              <span>if (!cacheManager.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("portal_login_proxies_view"))</span>
            </li>
          </ul>
        </ul>
        <ul>
          <li>
            <i class="i0" tooltip="public method"></i>
            <span>PortalCurrentIdentityCanProxyFor(int personNo):</span>
            <span class="t1">bool</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(171,46) </span>
              <span>if (CacheManager.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("portal_login_proxies_view_everyone", useImpersonatorPersonSecurity: CacheManager.CurrentIdentity.IsInProxySession))</span>
            </li>
          </ul>
        </ul>
      </ul>
      <ul>
        <li>
          <i class="i3" tooltip="public class"></i>
          <span class="t3">ed.Domain.OA.Transient.</span>
          <span>RegisteredPerson</span>
        </li>
        <ul>
          <li>
            <i class="i4" tooltip="public property"></i>
            <span>CanBeUnregistered:</span>
            <span class="t1">bool</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(49,53) </span>
              <span>return CacheManager.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("training_user_registration_register_unregister") &amp;&amp;</span>
            </li>
          </ul>
        </ul>
      </ul>
      <ul>
        <li>
          <i class="i3" tooltip="public class"></i>
          <span class="t3">ed.Domain.OA.</span>
          <span>UserPossibleActionsInPortal</span>
        </li>
        <ul>
          <li>
            <i class="i5" tooltip="public constructor"></i>
            <span>UserPossibleActionsInPortal(Schedule schedule, int personNo, int? registrationNoPN)</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(14,82) </span>
              <span>IsAccessGrantedForportal_training_catalog_register = CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("training_user_registration_register");</span>
            </li>
          </ul>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(15,93) </span>
              <span>IsAccessGrantedForportal_training_catalog_register_unregister = CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("training_user_registration_register_unregister");</span>
            </li>
          </ul>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(16,84) </span>
              <span>IsAccessGrantedForSelfassign_Waitinglist_To_Schedule = CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("training_user_registration_register_schedule_waitinglist");</span>
            </li>
          </ul>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(17,76) </span>
              <span>IsAccessGrantedForPortalNavigateToPeriodList = CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("training_schedule_view");</span>
            </li>
          </ul>
        </ul>
      </ul>
      <ul>
        <li>
          <i class="i3" tooltip="public class"></i>
          <span class="t3">ed.Domain.Queries.</span>
          <span>Organizations</span>
        </li>
        <ul>
          <li>
            <i class="i0" tooltip="internal static method"></i>
            <span>GetOrganizationListQuery(MainCacheManager mainCacheManager, bool applyFilterSeeAllOrganizations, out bool hasSearch):</span>
            <span class="t1">PassthruRdbQueryRdb&lt;Organization&gt;</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(59,51) </span>
              <span>!mainCacheManager.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("user_organization_view_see_all") &amp;&amp;</span>
            </li>
          </ul>
        </ul>
      </ul>
      <ul>
        <li>
          <i class="i3" tooltip="public class"></i>
          <span class="t3">ed.Web.MsMVC.Attributes.</span>
          <span>AuthorizeWithAcpAttribute</span>
        </li>
        <ul>
          <li>
            <i class="i0" tooltip="protected override method"></i>
            <span>AuthorizeCore(HttpContextBase httpContext):</span>
            <span class="t1">bool</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(27,47) </span>
              <span>if (!cacheManager.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>(string.Join(",", Acps)))</span>
            </li>
          </ul>
        </ul>
      </ul>
      <ul>
        <li>
          <i class="i3" tooltip="public class"></i>
          <span class="t3">ed.Web.MsMVC.Controllers.</span>
          <span>CommunityJSONController</span>
        </li>
        <ul>
          <li>
            <i class="i0" tooltip="public method"></i>
            <span>GetDiscussionGroupData(int id, int numberOfPosts, int numberOfReplies, int[] discussionGroupItemNos):</span>
            <span class="t1">ActionResult</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(37,81) </span>
              <span>bool currentIdentityCanCreateNewPost = CacheManager.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("portal_community_post") &amp;&amp; discussionGroup.IsCurrentIdentityJoined;</span>
            </li>
          </ul>
        </ul>
      </ul>
      <ul>
        <li>
          <i class="i3" tooltip="public class"></i>
          <span class="t3">ed.Web.MsMVC.Controllers.</span>
          <span>JSONController</span>
        </li>
        <ul>
          <li>
            <i class="i0" tooltip="public method"></i>
            <span>TM_GetManagerRegistrationInformation(int id):</span>
            <span class="t1">ActionResult</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(109,54) </span>
              <span>if (CacheManager.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("user_user_view") &amp;&amp;</span>
            </li>
          </ul>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(115,54) </span>
              <span>if (CacheManager.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("training_registration_approval_manage") &amp;&amp;</span>
            </li>
          </ul>
        </ul>
        <ul>
          <li>
            <i class="i0" tooltip="public method"></i>
            <span>TM_GetManagerWaitingListInformation(int id):</span>
            <span class="t1">ActionResult</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(178,50) </span>
              <span>if (CacheManager.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("training_schedule_view") &amp;&amp;</span>
            </li>
          </ul>
        </ul>
        <ul>
          <li>
            <i class="i0" tooltip="public method"></i>
            <span>TM_GetRegistrationInformation(int id):</span>
            <span class="t1">ActionResult</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(52,54) </span>
              <span>if (CacheManager.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("portal_my_training_view"))</span>
            </li>
          </ul>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(70,104) </span>
              <span>if (trainingData.LearningActivityCanHaveDiscussion &amp;&amp; CacheManager.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("portal_community_reply"))</span>
            </li>
          </ul>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(82,54) </span>
              <span>CacheManager.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("portal_my_training_view_surveys") &amp;&amp;</span>
            </li>
          </ul>
        </ul>
        <ul>
          <li>
            <i class="i0" tooltip="public method"></i>
            <span>TM_GetWaitingListInformation(int id):</span>
            <span class="t1">ActionResult</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(152,54) </span>
              <span>if (CacheManager.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("portal_training_catalog_view")</span>
            </li>
          </ul>
        </ul>
        <ul>
          <li>
            <i class="i0" tooltip="public method"></i>
            <span>TM_ManagerRemoveFromLearningActivityWaitingList(int id):</span>
            <span class="t1">ActionResult</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(308,50) </span>
              <span>CacheManager.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("training_user_registration_register_training_waitinglist") &amp;&amp;</span>
            </li>
          </ul>
        </ul>
        <ul>
          <li>
            <i class="i0" tooltip="public method"></i>
            <span>TM_ManagerUnregisterFromSchedule(int id):</span>
            <span class="t1">ActionResult</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(208,50) </span>
              <span>if (CacheManager.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("training_schedule_view") &amp;&amp;</span>
            </li>
          </ul>
        </ul>
        <ul>
          <li>
            <i class="i0" tooltip="public method"></i>
            <span>TM_RemoveFromLearningActivityWaitingList(int id):</span>
            <span class="t1">ActionResult</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(354,57) </span>
              <span>&amp;&amp; CacheManager.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("portal_training_catalog_register_training_waitinglist"))</span>
            </li>
          </ul>
        </ul>
      </ul>
      <ul>
        <li>
          <i class="i3" tooltip="public class"></i>
          <span class="t3">ed.Web.MsMVC.Controllers.</span>
          <span>TrainingCatalogController</span>
        </li>
        <ul>
          <li>
            <i class="i0" tooltip="public method"></i>
            <span>Index():</span>
            <span class="t1">ActionResult</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(32,46) </span>
              <span>CacheManager.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("portal_training_catalog_menu_categories"))</span>
            </li>
          </ul>
        </ul>
      </ul>
      <ul>
        <li>
          <i class="i3" tooltip="public class"></i>
          <span class="t3">ed.Web.MsMVC.Controllers.</span>
          <span>UsersInWaitingListController</span>
        </li>
        <ul>
          <li>
            <i class="i0" tooltip="public method"></i>
            <span>Index_Read(DataSourceRequest request, string quickSearchText, PersonFilters wsw):</span>
            <span class="t1">ActionResult</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(51,56) </span>
              <span>bool hasAcp = CacheManager.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("training_schedule_view");</span>
            </li>
          </ul>
        </ul>
      </ul>
      <ul>
        <li>
          <i class="i3" tooltip="public class"></i>
          <span class="t3">ed.Web.MsMVC.Controllers.</span>
          <span>UsersWithMandatoryTrainingCompletionController</span>
        </li>
        <ul>
          <li>
            <i class="i0" tooltip="private method"></i>
            <span>GetUsersWithMandatoryTrainingCompletionStub(int personNo):</span>
            <span class="t1">MandatoryTrainingsForUserStub</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(83,60) </span>
              <span>bool hasAcp = CacheManager.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("training_schedule_view");</span>
            </li>
          </ul>
        </ul>
      </ul>
      <ul>
        <li>
          <i class="i3" tooltip="public class"></i>
          <span class="t3">ed.Web.MsMVC.Models.Community.</span>
          <span>DiscussionGroupItemJSONData</span>
        </li>
        <ul>
          <li>
            <i class="i5" tooltip="public constructor"></i>
            <span>DiscussionGroupItemJSONData(DiscussionGroupItem discussionGroupItem, int numberOfReplies)</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(37,92) </span>
              <span>bool currentUserHasReplyAcp = discussionGroupItem.CacheManager.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("portal_community_reply");</span>
            </li>
          </ul>
        </ul>
      </ul>
      <ul>
        <li>
          <i class="i3" tooltip="public class"></i>
          <span class="t3">ed.Web.MsMVC.Models.InstructorSchedule.</span>
          <span>ScheduleListStub</span>
        </li>
        <ul>
          <li>
            <i class="i0" tooltip="private method"></i>
            <span>CreateActionMenuItems():</span>
            <span class="t1">void</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(217,46) </span>
              <span>if (CacheManager.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>( ↵ "training_schedule_view,training_user_registration_view,training_waiting_list_view")</span>
            </li>
          </ul>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(235,46) </span>
              <span>if (CacheManager.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("training_supervision_by_schedule_view"))</span>
            </li>
          </ul>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(253,46) </span>
              <span>if (CacheManager.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("training_user_registration_view"))</span>
            </li>
          </ul>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(268,65) </span>
              <span>if (IsExpressCourse &amp;&amp; CacheManager.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("portal_my_schedule_view"))</span>
            </li>
          </ul>
        </ul>
      </ul>
      <ul>
        <li>
          <i class="i3" tooltip="public class"></i>
          <span class="t3">ed.Web.MsMVC.Models.Registration.</span>
          <span>RegistrationDetailsStub</span>
        </li>
        <ul>
          <li>
            <i class="i5" tooltip="public constructor"></i>
            <span>RegistrationDetailsStub(ICacheManager cacheManager, int registrationNo)</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(115,75) </span>
              <span>CanBeModifiedByCurrentIdentity = cacheManager.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("training_registration_approval_manage")</span>
            </li>
          </ul>
        </ul>
      </ul>
      <ul>
        <li>
          <i class="i3" tooltip="public class"></i>
          <span class="t3">ed.Web.MsMVC.Models.SupervisorDashboard.</span>
          <span>CertificationExpirationsWidgetInfo</span>
        </li>
        <ul>
          <li>
            <i class="i0" tooltip="public override method"></i>
            <span>IsAccessGrantedForUser(IIdentity user):</span>
            <span class="t1">bool</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(296,25) </span>
              <span>return user.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("user_skill_history_view") &amp;&amp;</span>
            </li>
          </ul>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(297,25) </span>
              <span>user.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("my_team_view_certification_expirations");</span>
            </li>
          </ul>
        </ul>
      </ul>
      <ul>
        <li>
          <i class="i3" tooltip="public class"></i>
          <span class="t3">ed.Web.MsMVC.Models.SupervisorDashboard.</span>
          <span>MandatoryTrainingCompletionWidgetInfo</span>
        </li>
        <ul>
          <li>
            <i class="i0" tooltip="public override method"></i>
            <span>IsAccessGrantedForUser(IIdentity user):</span>
            <span class="t1">bool</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(213,25) </span>
              <span>return user.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("user_user_view") &amp;&amp;</span>
            </li>
          </ul>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(214,25) </span>
              <span>user.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("my_team_view_users_with_mandatory_training_completion");</span>
            </li>
          </ul>
        </ul>
      </ul>
      <ul>
        <li>
          <i class="i3" tooltip="public class"></i>
          <span class="t3">ed.Web.MsMVC.Models.SupervisorDashboard.</span>
          <span>MyReportsWidgetInfo</span>
        </li>
        <ul>
          <li>
            <i class="i0" tooltip="public override method"></i>
            <span>IsAccessGrantedForUser(IIdentity user):</span>
            <span class="t1">bool</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(326,25) </span>
              <span>return user.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("report_report_view") &amp;&amp;</span>
            </li>
          </ul>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(327,25) </span>
              <span>user.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("my_team_view_reports");</span>
            </li>
          </ul>
        </ul>
      </ul>
      <ul>
        <li>
          <i class="i3" tooltip="public class"></i>
          <span class="t3">ed.Web.MsMVC.Models.SupervisorDashboard.</span>
          <span>PeriodsOfScheduleStub</span>
        </li>
        <ul>
          <li>
            <i class="i5" tooltip="public constructor"></i>
            <span>PeriodsOfScheduleStub(Schedule schedule, SchedulesForUserEntity entity)</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(188,68) </span>
              <span>CanRegisterUser = !IsUserRegistered &amp;&amp; currentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("training_user_registration_register");</span>
            </li>
          </ul>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(189,91) </span>
              <span>CanUnregisterUser = IsUserRegistered &amp;&amp; schedule.CacheManager.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("training_user_registration_register_unregister");</span>
            </li>
          </ul>
        </ul>
      </ul>
      <ul>
        <li>
          <i class="i3" tooltip="public class"></i>
          <span class="t3">ed.Web.MsMVC.Models.SupervisorDashboard.</span>
          <span>RegistrationsPendingApprovalWidgetInfo</span>
        </li>
        <ul>
          <li>
            <i class="i0" tooltip="public override method"></i>
            <span>IsAccessGrantedForUser(IIdentity user):</span>
            <span class="t1">bool</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(182,25) </span>
              <span>return user.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("training_registration_approval_view") &amp;&amp;</span>
            </li>
          </ul>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(183,25) </span>
              <span>user.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("my_team_view_registration_approvals");</span>
            </li>
          </ul>
        </ul>
      </ul>
      <ul>
        <li>
          <i class="i3" tooltip="public class"></i>
          <span class="t3">ed.Web.MsMVC.Models.SupervisorDashboard.</span>
          <span>ScheduledTrainingWidgetInfo</span>
        </li>
        <ul>
          <li>
            <i class="i0" tooltip="public override method"></i>
            <span>IsAccessGrantedForUser(IIdentity user):</span>
            <span class="t1">bool</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(270,25) </span>
              <span>return user.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("user_user_view") &amp;&amp;</span>
            </li>
          </ul>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(271,25) </span>
              <span>user.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("my_team_view_scheduled_training");</span>
            </li>
          </ul>
        </ul>
      </ul>
      <ul>
        <li>
          <i class="i3" tooltip="public class"></i>
          <span class="t3">ed.Web.MsMVC.Models.SupervisorDashboard.</span>
          <span>UsersInTrainingWaitingListWidgetInfo</span>
        </li>
        <ul>
          <li>
            <i class="i0" tooltip="public override method"></i>
            <span>IsAccessGrantedForUser(IIdentity user):</span>
            <span class="t1">bool</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(239,25) </span>
              <span>return user.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("my_team_view_users_in_training_waiting_list") &amp;&amp;</span>
            </li>
          </ul>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(240,25) </span>
              <span>user.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("training_user_registration_register") &amp;&amp;</span>
            </li>
          </ul>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(241,25) </span>
              <span>user.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("training_user_registration_register_training_waitinglist");</span>
            </li>
          </ul>
        </ul>
      </ul>
      <ul>
        <li>
          <i class="i3" tooltip="public class"></i>
          <span class="t3">ed.Web.MsMVC.Models.Training.</span>
          <span>TrainingData</span>
        </li>
        <ul>
          <li>
            <i class="i0" tooltip="internal method"></i>
            <span>CanAccessTrainingHistoryPageForThisTraining(ICacheManager cacheManager):</span>
            <span class="t1">bool</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(682,53) </span>
              <span>&amp;&amp; cacheManager.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("portal_my_training_view_show_my_history");</span>
            </li>
          </ul>
        </ul>
        <ul>
          <li>
            <i class="i0" tooltip="public method"></i>
            <span>ConfigureAccessibilityForLearningActivitiesInsideProgram(ICacheManager cacheManager, string refererIdForScheduleList):</span>
            <span class="t1">void</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(697,36) </span>
              <span>bool hasACP = Identity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("portal_training_catalog_register");</span>
            </li>
          </ul>
        </ul>
        <ul>
          <li>
            <i class="i0" tooltip="public method"></i>
            <span>ConfigureRetakeState(bool state):</span>
            <span class="t1">void</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(722,45) </span>
              <span>&amp;&amp; Identity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("portal_training_catalog_register")</span>
            </li>
          </ul>
        </ul>
        <ul>
          <li>
            <i class="i5" tooltip="public constructor"></i>
            <span>TrainingData(RegisteredTrainingRegistration registrationInfo)</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(226,53) </span>
              <span>&amp;&amp; Identity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("portal_my_training_view_rating");</span>
            </li>
          </ul>
        </ul>
      </ul>
      <ul>
        <li>
          <i class="i3" tooltip="public class"></i>
          <span class="t3">ed.Web.MsMVC.Models.Training.</span>
          <span>TrainingInfoStub</span>
        </li>
        <ul>
          <li>
            <i class="i0" tooltip="private method"></i>
            <span>CreateActionMenuItems(string controllerName, UrlHelper url, HttpContextBase context):</span>
            <span class="t1">void</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(304,49) </span>
              <span>&amp;&amp; CacheManager.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("portal_my_training_view_surveys"))</span>
            </li>
          </ul>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(314,49) </span>
              <span>&amp;&amp; CacheManager.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("portal_community_reply")</span>
            </li>
          </ul>
        </ul>
      </ul>
      <ul>
        <li>
          <i class="i3" tooltip="public class"></i>
          <span class="t3">ed.Web.MsMVC.Models.TrainingCatalog.</span>
          <span>AvailableSchedulesForTrainingListStub</span>
        </li>
        <ul>
          <li>
            <i class="i5" tooltip="public constructor"></i>
            <span>AvailableSchedulesForTrainingListStub(LearningActivity learningActivity, int? programScheduleNoPN, string id, string quickSearchText)</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(51,113) </span>
              <span>IsRatingEnabled = learningActivity.IsRatingEnabled &amp;&amp; learningActivity.CacheManager.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("portal_my_training_view_rating");</span>
            </li>
          </ul>
        </ul>
      </ul>
      <ul>
        <li>
          <i class="i3" tooltip="public class"></i>
          <span class="t3">ed.Web.MsMVC.Models.TrainingCatalog.</span>
          <span>TrainingCatalogStub</span>
        </li>
        <ul>
          <li>
            <i class="i4" tooltip="public property"></i>
            <span>HasMenuCategoriesSecurityAccessRightParameter:</span>
            <span class="t1">bool</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(168,55) </span>
              <span>get { return CacheManager.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("portal_training_catalog_menu_categories"); }</span>
            </li>
          </ul>
        </ul>
        <ul>
          <li>
            <i class="i4" tooltip="public property"></i>
            <span>HasMenuClassroomSecurityAccessRightParameter:</span>
            <span class="t1">bool</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(198,55) </span>
              <span>get { return CacheManager.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("portal_training_catalog_menu_classroom"); }</span>
            </li>
          </ul>
        </ul>
        <ul>
          <li>
            <i class="i4" tooltip="public property"></i>
            <span>HasMenuInWaitingListSecurityAccessRightParameter:</span>
            <span class="t1">bool</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(216,55) </span>
              <span>get { return CacheManager.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("portal_training_catalog_menu_in_waiting_list"); }</span>
            </li>
          </ul>
        </ul>
        <ul>
          <li>
            <i class="i4" tooltip="public property"></i>
            <span>HasMenuLanguageSecurityAccessRightParameter:</span>
            <span class="t1">bool</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(241,55) </span>
              <span>get { return CacheManager.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("portal_training_catalog_menu_language"); }</span>
            </li>
          </ul>
        </ul>
        <ul>
          <li>
            <i class="i4" tooltip="public property"></i>
            <span>HasMenuMostPopularSecurityAccessRightParameter:</span>
            <span class="t1">bool</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(178,55) </span>
              <span>get { return CacheManager.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("portal_training_catalog_menu_most_popular"); }</span>
            </li>
          </ul>
        </ul>
        <ul>
          <li>
            <i class="i4" tooltip="public property"></i>
            <span>HasMenuNewTrainingsSecurityAccessRightParameter:</span>
            <span class="t1">bool</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(183,55) </span>
              <span>get { return CacheManager.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("portal_training_catalog_menu_new_training"); }</span>
            </li>
          </ul>
        </ul>
        <ul>
          <li>
            <i class="i4" tooltip="public property"></i>
            <span>HasMenuOnlineSecurityAccessRightParameter:</span>
            <span class="t1">bool</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(203,55) </span>
              <span>get { return CacheManager.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("portal_training_catalog_menu_online"); }</span>
            </li>
          </ul>
        </ul>
        <ul>
          <li>
            <i class="i4" tooltip="public property"></i>
            <span>HasMenuProgramsSecurityAccessRightParameter:</span>
            <span class="t1">bool</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(193,55) </span>
              <span>get { return CacheManager.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("portal_training_catalog_menu_programs"); }</span>
            </li>
          </ul>
        </ul>
        <ul>
          <li>
            <i class="i4" tooltip="public property"></i>
            <span>HasMenuRegisteredSecurityAccessRightParameter:</span>
            <span class="t1">bool</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(226,55) </span>
              <span>get { return CacheManager.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("portal_training_catalog_menu_registered"); }</span>
            </li>
          </ul>
        </ul>
        <ul>
          <li>
            <i class="i4" tooltip="public property"></i>
            <span>HasMenuSelfEnrollmentSecurityAccessRightParameter:</span>
            <span class="t1">bool</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(231,55) </span>
              <span>get { return CacheManager.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("portal_training_catalog_menu_self_enrollment"); }</span>
            </li>
          </ul>
        </ul>
        <ul>
          <li>
            <i class="i4" tooltip="public property"></i>
            <span>HasMenuSuggestedTrainingSecurityAccessRightParameter:</span>
            <span class="t1">bool</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(173,55) </span>
              <span>get { return CacheManager.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("portal_training_catalog_menu_suggested_training"); }</span>
            </li>
          </ul>
        </ul>
        <ul>
          <li>
            <i class="i4" tooltip="public property"></i>
            <span>HasMenuTrainingCoordinatorEnrollmentSecurityAccessRightParameter:</span>
            <span class="t1">bool</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(236,55) </span>
              <span>get { return CacheManager.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("portal_training_catalog_menu_training_coordinator_enrollment"); }</span>
            </li>
          </ul>
        </ul>
        <ul>
          <li>
            <i class="i4" tooltip="public property"></i>
            <span>HasMenuVirtualClassroomSecurityAccessRightParameter:</span>
            <span class="t1">bool</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(209,53) </span>
              <span>return CacheManager.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("portal_training_catalog_menu_virtual_classroom") &amp;&amp;</span>
            </li>
          </ul>
        </ul>
        <ul>
          <li>
            <i class="i4" tooltip="public property"></i>
            <span>HasMenuWaitingForApprovalSecurityAccessRightParameter:</span>
            <span class="t1">bool</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(221,55) </span>
              <span>get { return CacheManager.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("portal_training_catalog_menu_waiting_for_approval"); }</span>
            </li>
          </ul>
        </ul>
        <ul>
          <li>
            <i class="i4" tooltip="public property"></i>
            <span>HasTrainingRequestSecurityAccessRightParameter:</span>
            <span class="t1">bool</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(188,55) </span>
              <span>get { return CacheManager.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("portal_training_catalog_training_request"); }</span>
            </li>
          </ul>
        </ul>
      </ul>
      <ul>
        <li>
          <i class="i3" tooltip="public class"></i>
          <span class="t3">ed.Web.MsMVC.Utils.</span>
          <span>ComplexControls&lt;TModel&gt;</span>
        </li>
        <ul>
          <li>
            <i class="i0" tooltip="public method"></i>
            <span>GetCommunityDiscussionGroupsConfigurationData(ICacheManager cacheManager, int discussionGroupNo):</span>
            <span class="t1">MvcHtmlString</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(96,80) </span>
              <span>currentPersonHasPostAccessRight = cacheManager.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("portal_community_post"),</span>
            </li>
          </ul>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(97,82) </span>
              <span>currentPersonHasManageAccessRight = cacheManager.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("portal_community_manage")</span>
            </li>
          </ul>
        </ul>
      </ul>
      <ul>
        <li>
          <i class="i3" tooltip="public class"></i>
          <span class="t3">ed.Web.MsMVC.Utils.</span>
          <span>EdHtmlHelper&lt;T&gt;</span>
        </li>
        <ul>
          <li>
            <i class="i0" tooltip="public method"></i>
            <span>GetRightMenu():</span>
            <span class="t1">MvcHtmlString</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(120,46) </span>
              <span>if (CacheManager.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("portal_news_view"))</span>
            </li>
          </ul>
        </ul>
        <ul>
          <li>
            <i class="i0" tooltip="public method"></i>
            <span>HasRightMenu():</span>
            <span class="t1">bool</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(38,49) </span>
              <span>|| CacheManager.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("portal_news_view")</span>
            </li>
          </ul>
        </ul>
      </ul>
      <ul>
        <li>
          <i class="i3" tooltip="public abstract class"></i>
          <span class="t3">ed.Web.MsMVC.Views.</span>
          <span>StrategiaWebViewPage&lt;T&gt;</span>
        </li>
        <ul>
          <li>
            <i class="i0" tooltip="public method"></i>
            <span>IsAccessGrantedForAcps(string acp):</span>
            <span class="t1">bool</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(49,49) </span>
              <span>return CacheManager.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>(acp);</span>
            </li>
          </ul>
        </ul>
      </ul>
      <ul>
        <li>
          <i class="i3" tooltip="public class"></i>
          <span class="t3">ed.Web.Mvc.</span>
          <span>AccountInfoController</span>
        </li>
        <ul>
          <li>
            <i class="i0" tooltip="protected override method"></i>
            <span>HandleActionSave(ActionEventArgs e):</span>
            <span class="t1">IOutcome</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(32,38) </span>
              <span>if (!CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("user_user_profile_edit_do_not_use_default_organization_for_new_user") &amp;&amp;</span>
            </li>
          </ul>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(38,38) </span>
              <span>if (!CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("user_user_profile_edit_do_not_use_default_portal_for_new_users"))</span>
            </li>
          </ul>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(43,38) </span>
              <span>if (!CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("user_user_profile_edit_do_not_auto_generate_external_id_for_new_user"))</span>
            </li>
          </ul>
        </ul>
      </ul>
      <ul>
        <li>
          <i class="i3" tooltip="public class"></i>
          <span class="t3">ed.Web.Mvc.</span>
          <span>BaseNavigator</span>
        </li>
        <ul>
          <li>
            <i class="i0" tooltip="private method"></i>
            <span>HasAccessRightParam(string acpParameters):</span>
            <span class="t1">bool</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(484,49) </span>
              <span>return CacheManager.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>(acpParameters ?? String.Empty);</span>
            </li>
          </ul>
        </ul>
        <ul>
          <li>
            <i class="i0" tooltip="public method"></i>
            <span>HasAccessRights(string accessRights):</span>
            <span class="t1">bool</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(479,49) </span>
              <span>return CacheManager.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>(accessRights);</span>
            </li>
          </ul>
        </ul>
      </ul>
      <ul>
        <li>
          <i class="i3" tooltip="public class"></i>
          <span class="t3">ed.Web.Mvc.</span>
          <span>BasePage</span>
        </li>
        <ul>
          <li>
            <i class="i0" tooltip="private method"></i>
            <span>SetControlsDelegates():</span>
            <span class="t1">void</span>
          </li>
          <ul>
            <li>
              <i class="i6" tooltip="Read access"></i>
              <span class="t2">(470,141) </span>
              <span>(iControl as ed.Web.Common.Interfaces.IHasAccessRights).AccessRights.IsAccessGrantedForAcp = Controller.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>;</span>
            </li>
          </ul>
        </ul>
      </ul>
      <ul>
        <li>
          <i class="i3" tooltip="public abstract class"></i>
          <span class="t3">ed.Web.Mvc.</span>
          <span>BaseRegistrationController&lt;EditableType&gt;</span>
        </li>
        <ul>
          <li>
            <i class="i4" tooltip="public property"></i>
            <span>HasACPParamForWaitingListToLearningActivity:</span>
            <span class="t1">bool</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(236,55) </span>
              <span>get { return CacheManager.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("training_user_registration_register_training_waitinglist") &amp;&amp;</span>
            </li>
          </ul>
        </ul>
        <ul>
          <li>
            <i class="i4" tooltip="public property"></i>
            <span>HasACPParamForWaitingListToSchedule:</span>
            <span class="t1">bool</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(243,55) </span>
              <span>get { return CacheManager.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("training_user_registration_register_schedule_waitinglist"); }</span>
            </li>
          </ul>
        </ul>
      </ul>
      <ul>
        <li>
          <i class="i3" tooltip="public class"></i>
          <span class="t3">ed.Web.Mvc.</span>
          <span>ManagerUserProfileController</span>
        </li>
        <ul>
          <li>
            <i class="i4" tooltip="public override property"></i>
            <span>BranchSearchDropDownWebServiceMethodName:</span>
            <span class="t1">string</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(34,42) </span>
              <span>get { return CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("user_user_profile_edit_allow_association_of_user_to_any_branch") ? base.BranchSearchDropDownWebServiceMethodName : "LoadBranchesThatISupervise"; }</span>
            </li>
          </ul>
        </ul>
        <ul>
          <li>
            <i class="i4" tooltip="public override property"></i>
            <span>DepartmentSearchDropDownWebServiceMethodName:</span>
            <span class="t1">string</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(29,42) </span>
              <span>…tIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("user_user_profile_edit_allow_association_of_user_to_any_department") ? base.DepartmentSearchDropDownWebServiceMethodName : "LoadDepartmentsThatISupervise"; }</span>
            </li>
          </ul>
        </ul>
        <ul>
          <li>
            <i class="i4" tooltip="public override property"></i>
            <span>OrganizationSearchDropDownWebServiceMethodName:</span>
            <span class="t1">string</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(41,40) </span>
              <span>return CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("user_user_profile_edit_allow_association_of_user_to_any_organization") ?</span>
            </li>
          </ul>
        </ul>
        <ul>
          <li>
            <i class="i4" tooltip="public override property"></i>
            <span>RoleSearchDropDownWebServiceMethodName:</span>
            <span class="t1">string</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(24,42) </span>
              <span>get { return CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("user_user_profile_edit_show_all_role_in_user_profile") ? base.RoleSearchDropDownWebServiceMethodName : "LoadRolesFilteredByObjectRights"; }</span>
            </li>
          </ul>
        </ul>
      </ul>
      <ul>
        <li>
          <i class="i3" tooltip="public class"></i>
          <span class="t3">ed.Web.Mvc.</span>
          <span>RegistrationConflictResolverController</span>
        </li>
        <ul>
          <li>
            <i class="i4" tooltip="public property"></i>
            <span>HasACPParamForWaitingListToLearningActivity:</span>
            <span class="t1">bool</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(176,55) </span>
              <span>get { return CacheManager.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("training_user_registration_register_training_waitinglist"); }</span>
            </li>
          </ul>
        </ul>
        <ul>
          <li>
            <i class="i4" tooltip="public property"></i>
            <span>HasACPParamForWaitingListToSchedule:</span>
            <span class="t1">bool</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(182,55) </span>
              <span>get { return CacheManager.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("training_user_registration_register_schedule_waitinglist"); }</span>
            </li>
          </ul>
        </ul>
      </ul>
      <ul>
        <li>
          <i class="i3" tooltip="public class"></i>
          <span class="t3">ed.Web.Mvc.</span>
          <span>SupervisionByScheduleController</span>
        </li>
        <ul>
          <li>
            <i class="i4" tooltip="public property"></i>
            <span>CanModifyDaysExtensions:</span>
            <span class="t1">bool</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(357,53) </span>
              <span>CacheManager.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("training_supervision_manage_by_schedule_allow_to_grant_manual_extension");</span>
            </li>
          </ul>
        </ul>
      </ul>
      <ul>
        <li>
          <i class="i3" tooltip="public class"></i>
          <span class="t3">ed.Web.Mvc.</span>
          <span>SupervisorDashboardController</span>
        </li>
        <ul>
          <li>
            <i class="i4" tooltip="public property"></i>
            <span>IsApprovalPanelVisible:</span>
            <span class="t1">bool</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(65,42) </span>
              <span>get { return CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("training_registration_approval_view"); }</span>
            </li>
          </ul>
        </ul>
        <ul>
          <li>
            <i class="i4" tooltip="public property"></i>
            <span>IsCertificationDueForRenewalPanelVisible:</span>
            <span class="t1">bool</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(85,42) </span>
              <span>get { return CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("user_skill_history_view"); }</span>
            </li>
          </ul>
        </ul>
        <ul>
          <li>
            <i class="i4" tooltip="public property"></i>
            <span>IsDevelopmentPlansPanelVisible:</span>
            <span class="t1">bool</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(90,42) </span>
              <span>get { return CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("user_developement_plan_view"); }</span>
            </li>
          </ul>
        </ul>
        <ul>
          <li>
            <i class="i4" tooltip="public property"></i>
            <span>IsEvaluationsPanelVisible:</span>
            <span class="t1">bool</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(95,42) </span>
              <span>get { return CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("user_evaluation_view"); }</span>
            </li>
          </ul>
        </ul>
        <ul>
          <li>
            <i class="i4" tooltip="public property"></i>
            <span>IsReportsPanelVisible:</span>
            <span class="t1">bool</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(70,42) </span>
              <span>get { return CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("report_report_view"); }</span>
            </li>
          </ul>
        </ul>
        <ul>
          <li>
            <i class="i4" tooltip="public property"></i>
            <span>IsUsersInTrainingPanelVisible:</span>
            <span class="t1">bool</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(100,42) </span>
              <span>get { return CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("training_user_registration_view"); }</span>
            </li>
          </ul>
        </ul>
        <ul>
          <li>
            <i class="i4" tooltip="public property"></i>
            <span>IsUsersInTrainingWaitingListPanelVisible:</span>
            <span class="t1">bool</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(80,42) </span>
              <span>get { return CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("training_waiting_list_view"); }</span>
            </li>
          </ul>
        </ul>
        <ul>
          <li>
            <i class="i4" tooltip="public property"></i>
            <span>IsUsersWithTrainingPlanPanelVisible:</span>
            <span class="t1">bool</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(75,42) </span>
              <span>get { return CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("user_job_profile_training_skill_association_edit"); }</span>
            </li>
          </ul>
        </ul>
      </ul>
      <ul>
        <li>
          <i class="i3" tooltip="public class"></i>
          <span class="t3">ed.Web.Site.Manager.Certification.</span>
          <span>Details</span>
        </li>
        <ul>
          <li>
            <i class="i0" tooltip="protected override method"></i>
            <span>OnLoadComplete(EventArgs e):</span>
            <span class="t1">void</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(17,50) </span>
              <span>else if (!Controller.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("skill_certification_view_automatic_renewal"))</span>
            </li>
          </ul>
        </ul>
      </ul>
      <ul>
        <li>
          <i class="i3" tooltip="public class"></i>
          <span class="t3">ed.Web.Site.Manager.FastRegistration.</span>
          <span>FastRegistration</span>
        </li>
        <ul>
          <li>
            <i class="i0" tooltip="protected override method"></i>
            <span>OnPreRender(EventArgs e):</span>
            <span class="t1">void</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(77,64) </span>
              <span>!FastRegistrationController.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("training_fast_registration_allow_to_change_lesson_status"))</span>
            </li>
          </ul>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(92,45) </span>
              <span>if (!Controller.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("training_user_registration_register_do_not_send_notification"))</span>
            </li>
          </ul>
        </ul>
      </ul>
      <ul>
        <li>
          <i class="i3" tooltip="public class"></i>
          <span class="t3">ed.Web.Site.Manager.LearningActivity.</span>
          <span>List</span>
        </li>
        <ul>
          <li>
            <i class="i0" tooltip="private method"></i>
            <span>IsUserAllowedToCreateAtLeastOneTypeOfTraining():</span>
            <span class="t1">bool</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(58,47) </span>
              <span>return Controller.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("training_training_edit_create_express_training") ||</span>
            </li>
          </ul>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(59,47) </span>
              <span>Controller.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("training_training_edit_create_ed_online_training") ||</span>
            </li>
          </ul>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(60,47) </span>
              <span>Controller.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("training_training_edit_create_rustici_training") ||</span>
            </li>
          </ul>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(61,47) </span>
              <span>Controller.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("training_training_edit_create_xapi_training") ||</span>
            </li>
          </ul>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(62,47) </span>
              <span>Controller.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("training_training_edit_create_program_training");</span>
            </li>
          </ul>
        </ul>
        <ul>
          <li>
            <i class="i0" tooltip="protected override method"></i>
            <span>OnLoad(EventArgs e):</span>
            <span class="t1">void</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(18,48) </span>
              <span>if (Controller.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("training_training_edit_create_express_training"))</span>
            </li>
          </ul>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(22,48) </span>
              <span>if (Controller.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("training_training_edit_create_ed_online_training"))</span>
            </li>
          </ul>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(26,48) </span>
              <span>if (Controller.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("training_training_edit_create_rustici_training"))</span>
            </li>
          </ul>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(30,48) </span>
              <span>if (Controller.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("training_training_edit_create_xapi_training"))</span>
            </li>
          </ul>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(34,48) </span>
              <span>if (Controller.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("training_training_edit_create_program_training"))</span>
            </li>
          </ul>
        </ul>
      </ul>
      <ul>
        <li>
          <i class="i3" tooltip="public class"></i>
          <span class="t3">ed.Web.Site.Manager.Schedule.</span>
          <span>ScheduleDetails</span>
        </li>
        <ul>
          <li>
            <i class="i0" tooltip="private method"></i>
            <span>EnabledAutomaticExtensionsRows():</span>
            <span class="t1">void</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(572,53) </span>
              <span>!ScheduleController.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("training_schedule_edit_allow_to_override_extension_default_values"))</span>
            </li>
          </ul>
        </ul>
        <ul>
          <li>
            <i class="i0" tooltip="public method"></i>
            <span>IsExternalIdEditable():</span>
            <span class="t1">bool</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(259,55) </span>
              <span>return ScheduleController.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("training_schedule_edit_allow_external_id_modification");</span>
            </li>
          </ul>
        </ul>
      </ul>
      <ul>
        <li>
          <i class="i3" tooltip="public class"></i>
          <span class="t3">ed.Web.Site.Manager.SupervisionBySchedules.</span>
          <span>SupervisionBySchedule</span>
        </li>
        <ul>
          <li>
            <i class="i0" tooltip="private method"></i>
            <span>SetupRegistrationGridHyperlink():</span>
            <span class="t1">void</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(98,79) </span>
              <span>…tIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("training_supervision_by_schedule_view_show_training_followup") &amp;&amp; SupervisionByScheduleController.HasUserDetails)</span>
            </li>
          </ul>
        </ul>
      </ul>
      <ul>
        <li>
          <i class="i3" tooltip="public class"></i>
          <span class="t3">ed.Web.Site.Manager.TrainingManager.LearningActivity.UserControls.</span>
          <span>DiscussionButtons</span>
        </li>
        <ul>
          <li>
            <i class="i0" tooltip="private method"></i>
            <span>Page_PreRender(object sender, EventArgs e):</span>
            <span class="t1">void</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(15,44) </span>
              <span>!(Controller.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("training_training_view_discussion") &amp;&amp;</span>
            </li>
          </ul>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(16,44) </span>
              <span>Controller.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("portal_community_reply")) ||</span>
            </li>
          </ul>
        </ul>
      </ul>
      <ul>
        <li>
          <i class="i3" tooltip="public class"></i>
          <span class="t3">ed.Web.Site.User_Controls.</span>
          <span>PersonWaitingList</span>
        </li>
        <ul>
          <li>
            <i class="i0" tooltip="protected override method"></i>
            <span>OnPreRender(EventArgs e):</span>
            <span class="t1">void</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(17,62) </span>
              <span>if (!PersonWaitingListController.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("training_user_registration_register_training_waitinglist"))</span>
            </li>
          </ul>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(22,62) </span>
              <span>if (!PersonWaitingListController.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("training_user_registration_register_schedule_waitinglist"))</span>
            </li>
          </ul>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(27,62) </span>
              <span>if (!PersonWaitingListController.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("training_user_registration_register_unregister"))</span>
            </li>
          </ul>
        </ul>
      </ul>
      <ul>
        <li>
          <i class="i3" tooltip="public class"></i>
          <span class="t3">ed.Web.Site.User_Controls.</span>
          <span>Registration</span>
        </li>
        <ul>
          <li>
            <i class="i0" tooltip="protected override method"></i>
            <span>OnPreRender(EventArgs e):</span>
            <span class="t1">void</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(56,45) </span>
              <span>if (!Controller.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("training_user_registration_register_do_not_send_notification"))</span>
            </li>
          </ul>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(61,45) </span>
              <span>if (!Controller.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("training_schedule_register_only_allow_change_to_lesson_status"))</span>
            </li>
          </ul>
        </ul>
      </ul>
      <ul>
        <li>
          <i class="i3" tooltip="public class"></i>
          <span class="t3">ed.Web.Site.User_Controls.</span>
          <span>UserAuditTrailForCertificationsNewPanel</span>
        </li>
        <ul>
          <li>
            <i class="i4" tooltip="public property"></i>
            <span>CanCurrentIdentitySelectANewRenewalDateForGrantOrRenewal:</span>
            <span class="t1">bool</span>
          </li>
          <ul>
            <li>
              <i class="i2" tooltip="Invocation"></i>
              <span class="t2">(84,78) </span>
              <span>return CertificationUserAuditTrailController.CurrentIdentity.</span>
              <span class="t0">IsAccessGrantedForAcps</span>
              <span>("skill_certification_user_manage_allow_change_of_renewal_date")</span>
            </li>
          </ul>
        </ul>
      </ul>
    </ul>
  </body>
</html>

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




 




