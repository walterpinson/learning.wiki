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
Used for proxy functionality.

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

##### Usages
```CSharp
  <PresentationTier>\<Web>\<EdNet>\Areas\m\Views\Home\Index.cshtml
    (48,51) @if (CacheManager.CurrentIdentity.IsAccessGrantedForAcps("portal_my_training_view"))
  <PresentationTier>\<Web>\<EdNet>\Areas\m\Views\Trainings\Index.cshtml
    (7,35) @if (CacheManager.CurrentIdentity.IsAccessGrantedForAcps("portal_my_training_view_show_my_history"))
  <PresentationTier>\<Web>\<EdNet>\Areas\TMRegisterForManager\Views\SupervisorDashboard\SchedulesForUser\Index.cshtml
    (6,79) @if (CacheManager.CurrentIdentity.IsAccessGrantedForAcps("training_user_registration_register_training_waitinglist") &&
  <PresentationTier>\<Web>\<EdNet>\Areas\TMTrainingCatalogForManager\Views\SupervisorDashboard\SchedulesForUser\Index.cshtml
    (6,79) @if (CacheManager.CurrentIdentity.IsAccessGrantedForAcps("training_user_registration_register_training_waitinglist") &&
  <PresentationTier>\<Web>\<EdNet>\Areas\TrainingCatalogPopup\Views\TrainingCatalog\TrainingSelectionPopup.cshtml
    (34,46) if (CacheManager.CurrentIdentity.IsAccessGrantedForAcps(item.securityAccessRight))
  <PresentationTier>\<Web>\<EdNet>\Views\Home\Schedules\Index.cshtml
    (71,38) if (CacheManager.CurrentIdentity.IsAccessGrantedForAcps("training_schedule_view,training_user_registration_view,training_waiting_list_view,training_supervision_by_schedule_view"))
  <PresentationTier>\<Web>\<EdNet>\Views\Shared\LoginBox.cshtml
    (42,50) if (CacheManager.CurrentIdentity.IsAccessGrantedForAcps("portal_new_user_edit") &&
    (49,50) if (CacheManager.CurrentIdentity.IsAccessGrantedForAcps("portal_forgot_password_view"))
  <PresentationTier>\<Web>\<EdNet>\Views\Shared\TopLinks.cshtml
    (73,43) @if (CacheManager.CurrentIdentity.IsAccessGrantedForAcps("portal_help_view") && !string.IsNullOrEmpty(ViewBag.HelpFileUrl))
  <PresentationTier>\<Web>\<EdNet>\Views\Shared\TopLinksDropdown.cshtml
    (73,47) @if (CacheManager.CurrentIdentity.IsAccessGrantedForAcps("portal_help_view") && !string.IsNullOrEmpty(ViewBag.HelpFileUrl))
  <PresentationTier>\<Web>\<EdNet>\Views\SupervisorDashboard\Shared\SupervisorDashboard\RegistrationApproval\RegistrationApproval.cshtml
    (37,46) if (CacheManager.CurrentIdentity.IsAccessGrantedForAcps("training_registration_approval_manage"))
    (87,42) if (CacheManager.CurrentIdentity.IsAccessGrantedForAcps("training_registration_approval_manage"))
  <PresentationTier>\<Web>\<EdNet>\Views\SupervisorDashboard\Shared\SupervisorDashboard\RegistrationDetails\RegistrationDetails.cshtml
    (26,103) else if (!Model.IsWaitingForApproval && Model.HasRegistration && CacheManager.CurrentIdentity.IsAccessGrantedForAcps("training_user_registration_register_unregister"))
  <PresentationTier>\<Web>\<EdNet>\Views\SupervisorDashboard\Shared\SupervisorDashboard\ScheduledTraining\ScheduledTraining.cshtml
    (4,35) @if (CacheManager.CurrentIdentity.IsAccessGrantedForAcps("user_user_view,training_waiting_list_view"))
  <PresentationTier>\<Web>\<EdNet>\Views\SupervisorDashboard\Shared\SupervisorDashboard\SchedulesForUser\SchedulesForUser.cshtml
    (6,35) @if (CacheManager.CurrentIdentity.IsAccessGrantedForAcps("training_user_registration_register_training_waitinglist") &&
  <PresentationTier>\<Web>\<EdNet>\Views\SupervisorDashboard\Shared\SupervisorDashboard\UsersInWaitingList\UsersInWaitingList.cshtml
    (11,47) @if (CacheManager.CurrentIdentity.IsAccessGrantedForAcps("user_user_view,training_waiting_list_view"))
    (74,38) if (CacheManager.CurrentIdentity.IsAccessGrantedForAcps("training_user_registration_register_training_waitinglist"))
  <PresentationTier>\<Web>\<EdNet>\Views\SupervisorDashboard\Shared\SupervisorDashboard\UsersWithMandatoryTrainingCompletion\Index.cshtml
    (11,47) @if (CacheManager.CurrentIdentity.IsAccessGrantedForAcps("user_user_view"))
  <PresentationTier>\<Web>\<EdNet>\Views\TrainingCatalog\Shared\TrainingCatalog\ScheduleList\ScheduleList.cshtml
    (96,38) if (CacheManager.CurrentIdentity.IsAccessGrantedForAcps("portal_training_catalog_register_training_plan"))
    (137,38) if (CacheManager.CurrentIdentity.IsAccessGrantedForAcps("portal_training_catalog_register_training_waitinglist") && Model.IsWaitingListEnabled)
  <PresentationTier>\<Web>\<EdNet>\Views\Trainings\Shared\Feedback\Feedback.cshtml
    (7,46) if (CacheManager.CurrentIdentity.IsAccessGrantedForAcps("portal_community_reply"))
    (33,46) if (CacheManager.CurrentIdentity.IsAccessGrantedForAcps("portal_my_training_view_rating"))
    (55,46) if (CacheManager.CurrentIdentity.IsAccessGrantedForAcps("portal_my_training_view_surveys"))
  <PresentationTier>\<Web>\<EdNet>\Views\Trainings\Trainings\Index.cshtml
    (28,35) @if (CacheManager.CurrentIdentity.IsAccessGrantedForAcps("portal_my_training_view_show_waiting_for_approval")
    (42,38) if (CacheManager.CurrentIdentity.IsAccessGrantedForAcps("portal_training_catalog_view"))
    (55,35) @if (CacheManager.CurrentIdentity.IsAccessGrantedForAcps("portal_my_training_view_show_my_history")
    (85,46) if (CacheManager.CurrentIdentity.IsAccessGrantedForAcps("portal_training_catalog_view"))
    (89,46) if (CacheManager.CurrentIdentity.IsAccessGrantedForAcps("portal_training_catalog_training_request"))
  ed.Domain.Assessments.PersonSkillRecord
    HasSkillCertificationUserManageACP:bool
      (1472,59) get { return MainCacheManager.CurrentIdentity.IsAccessGrantedForAcps("skill_certification_user_manage"); }
    IsCustomStatusRowVisible:bool
      (1460,61) && MainCacheManager.CurrentIdentity.IsAccessGrantedForAcps("skill_certification_manage_view_custom_certification_status");
  ed.Domain.Coordination.SkillStateMachine
    PostProcess():void
      (61,76) && _personSkillRecord.MainCacheManager.CurrentIdentity.IsAccessGrantedForAcps("skill_certification_user_manage_reinstate_action")
      (72,104) && _personSkillRecord.MainCacheManager.CurrentIdentity.IsAccessGrantedForAcps("skill_certification_user_manage_allow_change_of_renewal_date")
  ed.Domain.OA.CurrentIdentityPossibleActionsInPortal
    CurrentIdentityPossibleActionsInPortal(Schedule schedule, int? registrationNoPN)
      (14,82) IsAccessGrantedForportal_training_catalog_register = CurrentIdentity.IsAccessGrantedForAcps("portal_training_catalog_register");
      (15,93) IsAccessGrantedForportal_training_catalog_register_unregister = CurrentIdentity.IsAccessGrantedForAcps("portal_training_catalog_register_unregister");
      (16,84) IsAccessGrantedForSelfassign_Waitinglist_To_Schedule = CurrentIdentity.IsAccessGrantedForAcps("portal_training_catalog_register_schedule_waitinglist");
  ed.Domain.OA.DiscussionGroupItem
    CanBeDeletedByCurrentIdentity:bool
      (127,57) return CacheManager.CurrentIdentity.IsAccessGrantedForAcps("portal_community_reply");
      (130,53) return CacheManager.CurrentIdentity.IsAccessGrantedForAcps("portal_community_manage");
  ed.Domain.OA.LearningActivity
    CanBeCheckedoutByCurrentIdentity:bool
      (1780,53) CacheManager.CurrentIdentity.IsAccessGrantedForAcps("training_training_edit") &&
  ed.Domain.OA.OrganizationalUnitSetting
    HasAssociateAcp:bool
      (67,81) public bool HasAssociateAcp { get { return CacheManager.CurrentIdentity.IsAccessGrantedForAcps(AccessRightLogicalNamePN + ACPSuffix_associate); } }
    HasModifyAcp:bool
      (68,78) public bool HasModifyAcp { get { return CacheManager.CurrentIdentity.IsAccessGrantedForAcps(AccessRightLogicalNamePN + ACPSuffix_manage); } }
    HasTranslateAcp:bool
      (66,81) public bool HasTranslateAcp { get { return CacheManager.CurrentIdentity.IsAccessGrantedForAcps(AccessRightLogicalNamePN + ACPSuffix_translate); } }
    HasViewAcp:bool
      (65,76) public bool HasViewAcp { get { return CacheManager.CurrentIdentity.IsAccessGrantedForAcps(AccessRightLogicalNamePN + ACPSuffix_view); } }
  ed.Domain.OA.Person
    ModificationAllowedOnUsersWhoCanProxyAssociation:bool
      (1569,94) return (CurrentIdentity.PersonNo == PersonNo && CacheManager.CurrentIdentity.IsAccessGrantedForAcps("user_login_proxies_edit")) ||
      (1570,50) CacheManager.CurrentIdentity.IsAccessGrantedForAcps("user_login_proxies_manage");
  ed.Domain.OA.PortalQuickLink
    CanAccessResource:bool
      (53,53) return CacheManager.CurrentIdentity.IsAccessGrantedForAcps("training_resource_view") &&
  ed.Domain.OA.Queries.Organizations
    GetFilteredOrganizations(ICacheManager cacheManager, string filterContextName, ListSortDirection listSortDirection, string sortExpression, int pageNo, int pageSize):IDocument
      (21,47) if (!cacheManager.CurrentIdentity.IsAccessGrantedForAcps("user_organization_view_see_all"))
  ed.Domain.OA.Queries.Persons
    GetImpersonatorPersonList(ICacheManager cacheManager, int pageNumber, int pageSize, string quickSearchText):DocumentWithServerSidePaging<Person>
      (359,63) canSeeEveryOne = cacheManager.CurrentIdentity.IsAccessGrantedForAcps("portal_login_proxies_view_everyone", useImpersonatorPersonSecurity: true);
      (365,63) canSeeEveryOne = cacheManager.CurrentIdentity.IsAccessGrantedForAcps("portal_login_proxies_view_everyone");
  ed.Domain.OA.Queries.Registrations
    IsAccessGrantedForPreview(ICacheManager cacheManager, int learningActivityNo):bool
      (34,46) if (cacheManager.CurrentIdentity.IsAccessGrantedForAcps("training_training_view"))
  ed.Domain.OA.Registration
    CanBeApprovedFromRegistrationApprovalPage:bool
      (1456,37) if (CurrentIdentity.IsAccessGrantedForAcps("training_registration_approval_manage_allow_approve_all_users"))
    CanBeApprovedFromTrainingRequestPage:bool
      (1469,37) if (CurrentIdentity.IsAccessGrantedForAcps("training_training_request_manage_allow_approve_all_users"))
    CanBeUnregistered:bool
      (1260,53) return CacheManager.CurrentIdentity.IsAccessGrantedForAcps("training_user_registration_register_allow_unregister_autoenrollment_schedule")
  ed.Domain.OA.Schedule
    UnregisterUser(Registration registration, bool dissociateFromAllPeriods, IList<Period> selectedPeriods):IOutcome
      (1338,99) if (registration.IsUserAssociatedToTheAutoenrollment && !CacheManager.CurrentIdentity.IsAccessGrantedForAcps("training_user_registration_register_allow_unregister_autoenrollment_schedule"))
  ed.Domain.OA.Security.SecurityGuard
    CanOpenTheProxyWindow(ICacheManager cacheManager):bool
      (193,47) if (!cacheManager.CurrentIdentity.IsAccessGrantedForAcps("portal_login_proxies_view"))
    PortalCurrentIdentityCanProxyFor(int personNo):bool
      (171,46) if (CacheManager.CurrentIdentity.IsAccessGrantedForAcps("portal_login_proxies_view_everyone", useImpersonatorPersonSecurity: CacheManager.CurrentIdentity.IsInProxySession))
  ed.Domain.OA.Transient.RegisteredPerson
    CanBeUnregistered:bool
      (49,53) return CacheManager.CurrentIdentity.IsAccessGrantedForAcps("training_user_registration_register_unregister") &&
  ed.Domain.OA.UserPossibleActionsInPortal
    UserPossibleActionsInPortal(Schedule schedule, int personNo, int? registrationNoPN)
      (14,82) IsAccessGrantedForportal_training_catalog_register = CurrentIdentity.IsAccessGrantedForAcps("training_user_registration_register");
      (15,93) IsAccessGrantedForportal_training_catalog_register_unregister = CurrentIdentity.IsAccessGrantedForAcps("training_user_registration_register_unregister");
      (16,84) IsAccessGrantedForSelfassign_Waitinglist_To_Schedule = CurrentIdentity.IsAccessGrantedForAcps("training_user_registration_register_schedule_waitinglist");
      (17,76) IsAccessGrantedForPortalNavigateToPeriodList = CurrentIdentity.IsAccessGrantedForAcps("training_schedule_view");
  ed.Domain.Queries.Organizations
    GetOrganizationListQuery(MainCacheManager mainCacheManager, bool applyFilterSeeAllOrganizations, out bool hasSearch):PassthruRdbQueryRdb<Organization>
      (59,51) !mainCacheManager.CurrentIdentity.IsAccessGrantedForAcps("user_organization_view_see_all") &&
  ed.Web.MsMVC.Attributes.AuthorizeWithAcpAttribute
    AuthorizeCore(HttpContextBase httpContext):bool
      (27,47) if (!cacheManager.CurrentIdentity.IsAccessGrantedForAcps(string.Join(",", Acps)))
  ed.Web.MsMVC.Controllers.CommunityJSONController
    GetDiscussionGroupData(int id, int numberOfPosts, int numberOfReplies, int[] discussionGroupItemNos):ActionResult
      (37,81) bool currentIdentityCanCreateNewPost = CacheManager.CurrentIdentity.IsAccessGrantedForAcps("portal_community_post") && discussionGroup.IsCurrentIdentityJoined;
  ed.Web.MsMVC.Controllers.JSONController
    TM_GetManagerRegistrationInformation(int id):ActionResult
      (109,54) if (CacheManager.CurrentIdentity.IsAccessGrantedForAcps("user_user_view") &&
      (115,54) if (CacheManager.CurrentIdentity.IsAccessGrantedForAcps("training_registration_approval_manage") &&
    TM_GetManagerWaitingListInformation(int id):ActionResult
      (178,50) if (CacheManager.CurrentIdentity.IsAccessGrantedForAcps("training_schedule_view") &&
    TM_GetRegistrationInformation(int id):ActionResult
      (52,54) if (CacheManager.CurrentIdentity.IsAccessGrantedForAcps("portal_my_training_view"))
      (70,104) if (trainingData.LearningActivityCanHaveDiscussion && CacheManager.CurrentIdentity.IsAccessGrantedForAcps("portal_community_reply"))
      (82,54) CacheManager.CurrentIdentity.IsAccessGrantedForAcps("portal_my_training_view_surveys") &&
    TM_GetWaitingListInformation(int id):ActionResult
      (152,54) if (CacheManager.CurrentIdentity.IsAccessGrantedForAcps("portal_training_catalog_view")
    TM_ManagerRemoveFromLearningActivityWaitingList(int id):ActionResult
      (308,50) CacheManager.CurrentIdentity.IsAccessGrantedForAcps("training_user_registration_register_training_waitinglist") &&
    TM_ManagerUnregisterFromSchedule(int id):ActionResult
      (208,50) if (CacheManager.CurrentIdentity.IsAccessGrantedForAcps("training_schedule_view") &&
    TM_RemoveFromLearningActivityWaitingList(int id):ActionResult
      (354,57) && CacheManager.CurrentIdentity.IsAccessGrantedForAcps("portal_training_catalog_register_training_waitinglist"))
  ed.Web.MsMVC.Controllers.TrainingCatalogController
    Index():ActionResult
      (32,46) CacheManager.CurrentIdentity.IsAccessGrantedForAcps("portal_training_catalog_menu_categories"))
  ed.Web.MsMVC.Controllers.UsersInWaitingListController
    Index_Read(DataSourceRequest request, string quickSearchText, PersonFilters wsw):ActionResult
      (51,56) bool hasAcp = CacheManager.CurrentIdentity.IsAccessGrantedForAcps("training_schedule_view");
  ed.Web.MsMVC.Controllers.UsersWithMandatoryTrainingCompletionController
    GetUsersWithMandatoryTrainingCompletionStub(int personNo):MandatoryTrainingsForUserStub
      (83,60) bool hasAcp = CacheManager.CurrentIdentity.IsAccessGrantedForAcps("training_schedule_view");
  ed.Web.MsMVC.Models.Community.DiscussionGroupItemJSONData
    DiscussionGroupItemJSONData(DiscussionGroupItem discussionGroupItem, int numberOfReplies)
      (37,92) bool currentUserHasReplyAcp = discussionGroupItem.CacheManager.CurrentIdentity.IsAccessGrantedForAcps("portal_community_reply");
  ed.Web.MsMVC.Models.InstructorSchedule.ScheduleListStub
    CreateActionMenuItems():void
      (217,46) if (CacheManager.CurrentIdentity.IsAccessGrantedForAcps( ↵ "training_schedule_view,training_user_registration_view,training_waiting_list_view")
      (235,46) if (CacheManager.CurrentIdentity.IsAccessGrantedForAcps("training_supervision_by_schedule_view"))
      (253,46) if (CacheManager.CurrentIdentity.IsAccessGrantedForAcps("training_user_registration_view"))
      (268,65) if (IsExpressCourse && CacheManager.CurrentIdentity.IsAccessGrantedForAcps("portal_my_schedule_view"))
  ed.Web.MsMVC.Models.Registration.RegistrationDetailsStub
    RegistrationDetailsStub(ICacheManager cacheManager, int registrationNo)
      (115,75) CanBeModifiedByCurrentIdentity = cacheManager.CurrentIdentity.IsAccessGrantedForAcps("training_registration_approval_manage")
  ed.Web.MsMVC.Models.SupervisorDashboard.CertificationExpirationsWidgetInfo
    IsAccessGrantedForUser(IIdentity user):bool
      (296,25) return user.IsAccessGrantedForAcps("user_skill_history_view") &&
      (297,25) user.IsAccessGrantedForAcps("my_team_view_certification_expirations");
  ed.Web.MsMVC.Models.SupervisorDashboard.MandatoryTrainingCompletionWidgetInfo
    IsAccessGrantedForUser(IIdentity user):bool
      (213,25) return user.IsAccessGrantedForAcps("user_user_view") &&
      (214,25) user.IsAccessGrantedForAcps("my_team_view_users_with_mandatory_training_completion");
  ed.Web.MsMVC.Models.SupervisorDashboard.MyReportsWidgetInfo
    IsAccessGrantedForUser(IIdentity user):bool
      (326,25) return user.IsAccessGrantedForAcps("report_report_view") &&
      (327,25) user.IsAccessGrantedForAcps("my_team_view_reports");
  ed.Web.MsMVC.Models.SupervisorDashboard.PeriodsOfScheduleStub
    PeriodsOfScheduleStub(Schedule schedule, SchedulesForUserEntity entity)
      (188,68) CanRegisterUser = !IsUserRegistered && currentIdentity.IsAccessGrantedForAcps("training_user_registration_register");
      (189,91) CanUnregisterUser = IsUserRegistered && schedule.CacheManager.CurrentIdentity.IsAccessGrantedForAcps("training_user_registration_register_unregister");
  ed.Web.MsMVC.Models.SupervisorDashboard.RegistrationsPendingApprovalWidgetInfo
    IsAccessGrantedForUser(IIdentity user):bool
      (182,25) return user.IsAccessGrantedForAcps("training_registration_approval_view") &&
      (183,25) user.IsAccessGrantedForAcps("my_team_view_registration_approvals");
  ed.Web.MsMVC.Models.SupervisorDashboard.ScheduledTrainingWidgetInfo
    IsAccessGrantedForUser(IIdentity user):bool
      (270,25) return user.IsAccessGrantedForAcps("user_user_view") &&
      (271,25) user.IsAccessGrantedForAcps("my_team_view_scheduled_training");
  ed.Web.MsMVC.Models.SupervisorDashboard.UsersInTrainingWaitingListWidgetInfo
    IsAccessGrantedForUser(IIdentity user):bool
      (239,25) return user.IsAccessGrantedForAcps("my_team_view_users_in_training_waiting_list") &&
      (240,25) user.IsAccessGrantedForAcps("training_user_registration_register") &&
      (241,25) user.IsAccessGrantedForAcps("training_user_registration_register_training_waitinglist");
  ed.Web.MsMVC.Models.Training.TrainingData
    CanAccessTrainingHistoryPageForThisTraining(ICacheManager cacheManager):bool
      (682,53) && cacheManager.CurrentIdentity.IsAccessGrantedForAcps("portal_my_training_view_show_my_history");
    ConfigureAccessibilityForLearningActivitiesInsideProgram(ICacheManager cacheManager, string refererIdForScheduleList):void
      (697,36) bool hasACP = Identity.IsAccessGrantedForAcps("portal_training_catalog_register");
    ConfigureRetakeState(bool state):void
      (722,45) && Identity.IsAccessGrantedForAcps("portal_training_catalog_register")
    TrainingData(RegisteredTrainingRegistration registrationInfo)
      (226,53) && Identity.IsAccessGrantedForAcps("portal_my_training_view_rating");
  ed.Web.MsMVC.Models.Training.TrainingInfoStub
    CreateActionMenuItems(string controllerName, UrlHelper url, HttpContextBase context):void
      (304,49) && CacheManager.CurrentIdentity.IsAccessGrantedForAcps("portal_my_training_view_surveys"))
      (314,49) && CacheManager.CurrentIdentity.IsAccessGrantedForAcps("portal_community_reply")
  ed.Web.MsMVC.Models.TrainingCatalog.AvailableSchedulesForTrainingListStub
    AvailableSchedulesForTrainingListStub(LearningActivity learningActivity, int? programScheduleNoPN, string id, string quickSearchText)
      (51,113) IsRatingEnabled = learningActivity.IsRatingEnabled && learningActivity.CacheManager.CurrentIdentity.IsAccessGrantedForAcps("portal_my_training_view_rating");
  ed.Web.MsMVC.Models.TrainingCatalog.TrainingCatalogStub
    HasMenuCategoriesSecurityAccessRightParameter:bool
      (168,55) get { return CacheManager.CurrentIdentity.IsAccessGrantedForAcps("portal_training_catalog_menu_categories"); }
    HasMenuClassroomSecurityAccessRightParameter:bool
      (198,55) get { return CacheManager.CurrentIdentity.IsAccessGrantedForAcps("portal_training_catalog_menu_classroom"); }
    HasMenuInWaitingListSecurityAccessRightParameter:bool
      (216,55) get { return CacheManager.CurrentIdentity.IsAccessGrantedForAcps("portal_training_catalog_menu_in_waiting_list"); }
    HasMenuLanguageSecurityAccessRightParameter:bool
      (241,55) get { return CacheManager.CurrentIdentity.IsAccessGrantedForAcps("portal_training_catalog_menu_language"); }
    HasMenuMostPopularSecurityAccessRightParameter:bool
      (178,55) get { return CacheManager.CurrentIdentity.IsAccessGrantedForAcps("portal_training_catalog_menu_most_popular"); }
    HasMenuNewTrainingsSecurityAccessRightParameter:bool
      (183,55) get { return CacheManager.CurrentIdentity.IsAccessGrantedForAcps("portal_training_catalog_menu_new_training"); }
    HasMenuOnlineSecurityAccessRightParameter:bool
      (203,55) get { return CacheManager.CurrentIdentity.IsAccessGrantedForAcps("portal_training_catalog_menu_online"); }
    HasMenuProgramsSecurityAccessRightParameter:bool
      (193,55) get { return CacheManager.CurrentIdentity.IsAccessGrantedForAcps("portal_training_catalog_menu_programs"); }
    HasMenuRegisteredSecurityAccessRightParameter:bool
      (226,55) get { return CacheManager.CurrentIdentity.IsAccessGrantedForAcps("portal_training_catalog_menu_registered"); }
    HasMenuSelfEnrollmentSecurityAccessRightParameter:bool
      (231,55) get { return CacheManager.CurrentIdentity.IsAccessGrantedForAcps("portal_training_catalog_menu_self_enrollment"); }
    HasMenuSuggestedTrainingSecurityAccessRightParameter:bool
      (173,55) get { return CacheManager.CurrentIdentity.IsAccessGrantedForAcps("portal_training_catalog_menu_suggested_training"); }
    HasMenuTrainingCoordinatorEnrollmentSecurityAccessRightParameter:bool
      (236,55) get { return CacheManager.CurrentIdentity.IsAccessGrantedForAcps("portal_training_catalog_menu_training_coordinator_enrollment"); }
    HasMenuVirtualClassroomSecurityAccessRightParameter:bool
      (209,53) return CacheManager.CurrentIdentity.IsAccessGrantedForAcps("portal_training_catalog_menu_virtual_classroom") &&
    HasMenuWaitingForApprovalSecurityAccessRightParameter:bool
      (221,55) get { return CacheManager.CurrentIdentity.IsAccessGrantedForAcps("portal_training_catalog_menu_waiting_for_approval"); }
    HasTrainingRequestSecurityAccessRightParameter:bool
      (188,55) get { return CacheManager.CurrentIdentity.IsAccessGrantedForAcps("portal_training_catalog_training_request"); }
  ed.Web.MsMVC.Utils.ComplexControls<TModel>
    GetCommunityDiscussionGroupsConfigurationData(ICacheManager cacheManager, int discussionGroupNo):MvcHtmlString
      (96,80) currentPersonHasPostAccessRight = cacheManager.CurrentIdentity.IsAccessGrantedForAcps("portal_community_post"),
      (97,82) currentPersonHasManageAccessRight = cacheManager.CurrentIdentity.IsAccessGrantedForAcps("portal_community_manage")
  ed.Web.MsMVC.Utils.EdHtmlHelper<T>
    GetRightMenu():MvcHtmlString
      (120,46) if (CacheManager.CurrentIdentity.IsAccessGrantedForAcps("portal_news_view"))
    HasRightMenu():bool
      (38,49) || CacheManager.CurrentIdentity.IsAccessGrantedForAcps("portal_news_view")
  ed.Web.MsMVC.Views.StrategiaWebViewPage<T>
    IsAccessGrantedForAcps(string acp):bool
      (49,49) return CacheManager.CurrentIdentity.IsAccessGrantedForAcps(acp);
  ed.Web.Mvc.AccountInfoController
    HandleActionSave(ActionEventArgs e):IOutcome
      (32,38) if (!CurrentIdentity.IsAccessGrantedForAcps("user_user_profile_edit_do_not_use_default_organization_for_new_user") &&
      (38,38) if (!CurrentIdentity.IsAccessGrantedForAcps("user_user_profile_edit_do_not_use_default_portal_for_new_users"))
      (43,38) if (!CurrentIdentity.IsAccessGrantedForAcps("user_user_profile_edit_do_not_auto_generate_external_id_for_new_user"))
  ed.Web.Mvc.BaseNavigator
    HasAccessRightParam(string acpParameters):bool
      (484,49) return CacheManager.CurrentIdentity.IsAccessGrantedForAcps(acpParameters ?? String.Empty);
    HasAccessRights(string accessRights):bool
      (479,49) return CacheManager.CurrentIdentity.IsAccessGrantedForAcps(accessRights);
  ed.Web.Mvc.BasePage
    SetControlsDelegates():void
      (470,141) (iControl as ed.Web.Common.Interfaces.IHasAccessRights).AccessRights.IsAccessGrantedForAcp = Controller.CurrentIdentity.IsAccessGrantedForAcps;
  ed.Web.Mvc.BaseRegistrationController<EditableType>
    HasACPParamForWaitingListToLearningActivity:bool
      (236,55) get { return CacheManager.CurrentIdentity.IsAccessGrantedForAcps("training_user_registration_register_training_waitinglist") &&
    HasACPParamForWaitingListToSchedule:bool
      (243,55) get { return CacheManager.CurrentIdentity.IsAccessGrantedForAcps("training_user_registration_register_schedule_waitinglist"); }
  ed.Web.Mvc.ManagerUserProfileController
    BranchSearchDropDownWebServiceMethodName:string
      (34,42) get { return CurrentIdentity.IsAccessGrantedForAcps("user_user_profile_edit_allow_association_of_user_to_any_branch") ? base.BranchSearchDropDownWebServiceMethodName : "LoadBranchesThatISupervise"; }
    DepartmentSearchDropDownWebServiceMethodName:string
      (29,42) …tIdentity.IsAccessGrantedForAcps("user_user_profile_edit_allow_association_of_user_to_any_department") ? base.DepartmentSearchDropDownWebServiceMethodName : "LoadDepartmentsThatISupervise"; }
    OrganizationSearchDropDownWebServiceMethodName:string
      (41,40) return CurrentIdentity.IsAccessGrantedForAcps("user_user_profile_edit_allow_association_of_user_to_any_organization") ?
    RoleSearchDropDownWebServiceMethodName:string
      (24,42) get { return CurrentIdentity.IsAccessGrantedForAcps("user_user_profile_edit_show_all_role_in_user_profile") ? base.RoleSearchDropDownWebServiceMethodName : "LoadRolesFilteredByObjectRights"; }
  ed.Web.Mvc.RegistrationConflictResolverController
    HasACPParamForWaitingListToLearningActivity:bool
      (176,55) get { return CacheManager.CurrentIdentity.IsAccessGrantedForAcps("training_user_registration_register_training_waitinglist"); }
    HasACPParamForWaitingListToSchedule:bool
      (182,55) get { return CacheManager.CurrentIdentity.IsAccessGrantedForAcps("training_user_registration_register_schedule_waitinglist"); }
  ed.Web.Mvc.SupervisionByScheduleController
    CanModifyDaysExtensions:bool
      (357,53) CacheManager.CurrentIdentity.IsAccessGrantedForAcps("training_supervision_manage_by_schedule_allow_to_grant_manual_extension");
  ed.Web.Mvc.SupervisorDashboardController
    IsApprovalPanelVisible:bool
      (65,42) get { return CurrentIdentity.IsAccessGrantedForAcps("training_registration_approval_view"); }
    IsCertificationDueForRenewalPanelVisible:bool
      (85,42) get { return CurrentIdentity.IsAccessGrantedForAcps("user_skill_history_view"); }
    IsDevelopmentPlansPanelVisible:bool
      (90,42) get { return CurrentIdentity.IsAccessGrantedForAcps("user_developement_plan_view"); }
    IsEvaluationsPanelVisible:bool
      (95,42) get { return CurrentIdentity.IsAccessGrantedForAcps("user_evaluation_view"); }
    IsReportsPanelVisible:bool
      (70,42) get { return CurrentIdentity.IsAccessGrantedForAcps("report_report_view"); }
    IsUsersInTrainingPanelVisible:bool
      (100,42) get { return CurrentIdentity.IsAccessGrantedForAcps("training_user_registration_view"); }
    IsUsersInTrainingWaitingListPanelVisible:bool
      (80,42) get { return CurrentIdentity.IsAccessGrantedForAcps("training_waiting_list_view"); }
    IsUsersWithTrainingPlanPanelVisible:bool
      (75,42) get { return CurrentIdentity.IsAccessGrantedForAcps("user_job_profile_training_skill_association_edit"); }
  ed.Web.Site.Manager.Certification.Details
    OnLoadComplete(EventArgs e):void
      (17,50) else if (!Controller.CurrentIdentity.IsAccessGrantedForAcps("skill_certification_view_automatic_renewal"))
  ed.Web.Site.Manager.FastRegistration.FastRegistration
    OnPreRender(EventArgs e):void
      (77,64) !FastRegistrationController.CurrentIdentity.IsAccessGrantedForAcps("training_fast_registration_allow_to_change_lesson_status"))
      (92,45) if (!Controller.CurrentIdentity.IsAccessGrantedForAcps("training_user_registration_register_do_not_send_notification"))
  ed.Web.Site.Manager.LearningActivity.List
    IsUserAllowedToCreateAtLeastOneTypeOfTraining():bool
      (58,47) return Controller.CurrentIdentity.IsAccessGrantedForAcps("training_training_edit_create_express_training") ||
      (59,47) Controller.CurrentIdentity.IsAccessGrantedForAcps("training_training_edit_create_ed_online_training") ||
      (60,47) Controller.CurrentIdentity.IsAccessGrantedForAcps("training_training_edit_create_rustici_training") ||
      (61,47) Controller.CurrentIdentity.IsAccessGrantedForAcps("training_training_edit_create_xapi_training") ||
      (62,47) Controller.CurrentIdentity.IsAccessGrantedForAcps("training_training_edit_create_program_training");
    OnLoad(EventArgs e):void
      (18,48) if (Controller.CurrentIdentity.IsAccessGrantedForAcps("training_training_edit_create_express_training"))
      (22,48) if (Controller.CurrentIdentity.IsAccessGrantedForAcps("training_training_edit_create_ed_online_training"))
      (26,48) if (Controller.CurrentIdentity.IsAccessGrantedForAcps("training_training_edit_create_rustici_training"))
      (30,48) if (Controller.CurrentIdentity.IsAccessGrantedForAcps("training_training_edit_create_xapi_training"))
      (34,48) if (Controller.CurrentIdentity.IsAccessGrantedForAcps("training_training_edit_create_program_training"))
  ed.Web.Site.Manager.Schedule.ScheduleDetails
    EnabledAutomaticExtensionsRows():void
      (572,53) !ScheduleController.CurrentIdentity.IsAccessGrantedForAcps("training_schedule_edit_allow_to_override_extension_default_values"))
    IsExternalIdEditable():bool
      (259,55) return ScheduleController.CurrentIdentity.IsAccessGrantedForAcps("training_schedule_edit_allow_external_id_modification");
  ed.Web.Site.Manager.SupervisionBySchedules.SupervisionBySchedule
    SetupRegistrationGridHyperlink():void
      (98,79) …tIdentity.IsAccessGrantedForAcps("training_supervision_by_schedule_view_show_training_followup") && SupervisionByScheduleController.HasUserDetails)
  ed.Web.Site.Manager.TrainingManager.LearningActivity.UserControls.DiscussionButtons
    Page_PreRender(object sender, EventArgs e):void
      (15,44) !(Controller.CurrentIdentity.IsAccessGrantedForAcps("training_training_view_discussion") &&
      (16,44) Controller.CurrentIdentity.IsAccessGrantedForAcps("portal_community_reply")) ||
  ed.Web.Site.User_Controls.PersonWaitingList
    OnPreRender(EventArgs e):void
      (17,62) if (!PersonWaitingListController.CurrentIdentity.IsAccessGrantedForAcps("training_user_registration_register_training_waitinglist"))
      (22,62) if (!PersonWaitingListController.CurrentIdentity.IsAccessGrantedForAcps("training_user_registration_register_schedule_waitinglist"))
      (27,62) if (!PersonWaitingListController.CurrentIdentity.IsAccessGrantedForAcps("training_user_registration_register_unregister"))
  ed.Web.Site.User_Controls.Registration
    OnPreRender(EventArgs e):void
      (56,45) if (!Controller.CurrentIdentity.IsAccessGrantedForAcps("training_user_registration_register_do_not_send_notification"))
      (61,45) if (!Controller.CurrentIdentity.IsAccessGrantedForAcps("training_schedule_register_only_allow_change_to_lesson_status"))
  ed.Web.Site.User_Controls.UserAuditTrailForCertificationsNewPanel
    CanCurrentIdentitySelectANewRenewalDateForGrantOrRenewal:bool
      (84,78) return CertificationUserAuditTrailController.CurrentIdentity.IsAccessGrantedForAcps("skill_certification_user_manage_allow_change_of_renewal_date")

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

### Page elements visibility logic
#### Top Menu Actions

<table>
<thead><tr>
<th>Action</th>
<th>Condition</th>
</tr></thead>
<tbody>
<tr>
<td>Proxy</td>
<td>Already in proxy session or 

```csharp
IIDentity.IsAccessGrantedForAcps("portal_login_proxies_view")
```

</td>
</tr>
<tr>
<td>My Account</td>
<td>

```CSharp
IIDentity.IsAccessGrantedForAcps("portal_my_profile_edit")
```

</td>
</tr>
<tr>
<td>Help</td>
<td>

```CSharp
IIDentity.IsAccessGrantedForAcps("portal_help_view")
```

</td>
</tr>
</tbody>
</table>

#### Schedule List
<table>
<thead><tr>
<th>Action</th>
<th>Condition</th>
</tr></thead>
<tbody>
<tr>
<td>Add to my training plan</td>
<td>
Training plan does not exists and

```CSharp
IIDentity.IsDefaultUser &&
IIDentity.IsAccessGrantedForAcps("portal_training_catalog_register_training_plan")
```

</td>
</tr>
<tr>
<td>Edit my training plan</td>
<td>
Training plan does exists and

```CSharp
IIDentity.IsDefaultUser &&
IIDentity.IsAccessGrantedForAcps("portal_training_catalog_register_training_plan")
```

</td>
</tr>
<tr>
<td>Register to waiting list</td>
<td>
Waiting is enabled for schedule and current user is not in waiting list and

```CSharp
IIDentity.IsAccessGrantedForAcps("portal_training_catalog_register_training_waitinglist")
```

</td>
</tr>
<tr>
<td>Unregister from waiting list</td>
<td>
Waiting is enabled for schedule and current user is in waiting list and

```CSharp
IIDentity.IsAccessGrantedForAcps("portal_training_catalog_register_training_waitinglist")
```

</td>
</tr>
<tr>
<td></td>
<td></td>
</tr>
</tbody>
</table>

#### My Training
<table>
<thead><tr>
<th>Action</th>
<th>Condition</th>
</tr></thead>
<tbody>
<tr>
<td>Show Trainings Pending Approvals</td>
<td>
There are trainnings that are pending approval and

```CSharp
IIDentity.IsAccessGrantedForAcps("portal_my_training_view_show_waiting_for_approval")
```

</td>
</tr>

<tr>
<td>Add training button</td>
<td>

**To show button that opens popup**

```CSharp
IIDentity.IsAccessGrantedForAcps("portal_training_catalog_view")
```



**Popup option to add from catalog** 

```CSharp
IIDentity.IsAccessGrantedForAcps("portal_training_catalog_view")
```

**Popup option to do training request**

```CSharp
IIDentity.IsAccessGrantedForAcps("portal_training_catalog_training_request")
```

</td>
</tr>

<tr>
<td>Show past trainings (history)</td>
<td>
There are past trainings and

```CSharp
IIDentity.IsAccessGrantedForAcps("portal_my_training_view_show_my_history")
```

</td>
</tr>

<tr>
<td></td>
<td></td>
</tr>
</tbody>
</table>

#### My Training - Training Details - Training Feedback
<table>
<thead><tr>
<th>Action</th>
<th>Condition</th>
</tr></thead>
<tbody>
<tr>
<td>Rate training form</td>
<td>
Rating is enabled for learning activity and

```CSharp
IIDentity.IsAccessGrantedForAcps("portal_my_training_view_rating")
```

</td>
</tr>
<tr>
<td>Survey form</td>
<td>
Survey is enabled for registration and

```CSharp
IIDentity.IsAccessGrantedForAcps("portal_my_training_view_surveys")
```

</td>
</tr>

<tr>
<td></td>
<td></td>
</tr>
</tbody>
</table>

### User visibility

It is part of logic to get user pending approval.  
This method is begining of pending apporval data and beind it we have inline sql script genaration
```CSharp
public static SupervisorDashboardPieChartDataset GetPersonsWaitingForApprovalDatasetForSpecificExpectedApprover(
                                                                                            ed.Model.Interfaces.ICacheManager cacheManager,
                                                                                            int expectedApproverPersonNo,
                                                                                            int? intervalValue1,
                                                                                            int? intervalValue2, bool showLowerLevels)
{
    return GetPersonsWaitingForApprovalDataset(cacheManager,
                                                expectedApproverPersonNo,
                                                intervalValue1,
                                                intervalValue2,
                                                showLowerLevels);
}
```

**Questions:**
Why branch/department supervisor does not see trainings pending approval?