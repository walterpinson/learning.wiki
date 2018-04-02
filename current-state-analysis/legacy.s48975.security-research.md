# Research:  Legacy Security Implementation

**March 2018**
### Contributors
| Name | Email | GitHub
| :--- | :--- | :---
| Milan Cihoric | milan.cihoric@peoplefluent.com | @pf-milan-cihoric
| Eric Davis | eric.davis@peoplefluent.com | @eric-davis
| Sachin Kumar | sachin.kumar@peoplefluent.com | @skdhatarwal
| Walter Pinson | walter.pinson@peoplefluent.com | @walterpinson

## Introduction
Rights management is beyond the scope of the current LMS Portal deliverable.  Therefore, the LMS Portal will be dependent upon the legacy LMS rights management features. Organizationally, the legacy rights management features are something that is not well understood at the degree of technical detail necessary to successfully leverge them in the LMS Portal implementation.  As such, these features are the focus on the research defined in [User Story S48975][1].

Software applications exist so that users can use them.  Users' actions and data visibility must be restricted to just that which is permissible.  This is achieved by (1) placing a security context on the user and (2) challenging that user's security context whenever access to a resource is attempted.  There is typically some management feature that allows for the creation and modification of such user security contexts.  

It is these capabilities that are the subject of this research.  By the end of this investigation, the development team should have a thorough understanding of how the Legacy LMS application approaches rights management, authorization, and authentication.

## Concepts

### Person
### Rights & Levels & Parameters
1. What is a security access right?
1. What is a security access level?
1. What is the logical relationship between rights and levels?

#### Security Access Rights
A Security Access Right is privilege, directly associated with an LMS feature.  As the universe of Security Access Rights is directly related to LMS features, the set can not be changed by customers and it cannot be changed by Peoplefluent except for the case of a new product release that includes a different feature set.

> Example Right: Reports

Security Access Rights can be assigned to Security Groups.

Security Access Rights can be assigned to Security Roles.

#### Security Levels
A Security Level qualifies a Security Access Right.  A Security Level cannot exist and, therefore, has no meaning outside of the context of a Security Access Right.  However, all Security Access Rights have at least one Security Level.

When a Security Access Right is associated to a Security Group, the newly associated Security Access Right is assigned the default Security Level.  It is then up to the user to change the Security Level if so desired.

> Example Right:  Reports<br>
> Example Level:  View!

![Levels](images/lms.legacy.security.rights-level.png)

#### Security Parameters
A Security Access Parameter qualifies a Security Level.  A Security Level Parameter cannot exist and, therefore, has no meaning outside the context of a Security Level; which, of course, has no meaning outside the context of a Security Access Right.  Not all Security Access Levels have associated Security Parameters, however.

When a Security Access Right / Security Level combination is associated with a Security Group, the user will be given the option to further qualify the Security Level with a Security Level Parameter.

> Example Right:  Reports <br>
> Example Level:  View! <br>
> Example Parameter:  Display Category Tree <br>
> Example Parameter:  Show Ed Reports

![Parameters](images/lms.legacy.security.rights-level-parameter.png)

#### Intended Use

### Organizational Unit

### Security Group

### User Visibility

### ~~Security~~ Impersonation Role
As it turns out, "Security" Roles only have meaning in the context of the User Impersonation / Proxy feature.  In order to reduce confusion, it has been suggested that this security object to referred to as an Impersonation Role.

Impersonation role can be defined having subset of access rights. During a selective impersonation session Impersonater's access rights get qualified from security group and impersonation role combined. in simple terms imperonation role works on top of impersonater's security group.

## Administration
### Security Groups
Customers can create as many security groups as they'd like.  But there are six (6) standard / default security groups that cannot be altered.

Default Security Groups

| Group Name | Description
| :--- | :---
| Branch Supervisor | blah
| Department Supervisor | blah
| Instructor | blah blah
| Learner | blah blah blah
| Learner New | Built-in group. All unauthenticated users are automatically considered members of this group.
| Supervisor | less blah blah

#### Rights Association w/ Levels
![Levels](images/lms.legacy.security.rights-level.png)

#### Rights Association w/ Levels Plus Parameters
![Parameters](images/lms.legacy.security.rights-level-parameter.png)


## Entities

| Name | Description
| :--- | :---
| User | Included for portal support
| Person | One person object for each LMS user
| SecurityGroup | ...
| SecurityAccessRight | ...
| SecurityLevel | ...
| SecurityParameter | ...
| SecurityRole | ...
| Organization | ...
| OrganizationalUnitSetting | ...

## Entity Relationship Diagram
![Security Db Schema](images/lms.legacy.security.schema.png)



| SecurityLevelNo | SystemTranslationNo | LogicalName
| :--- | :--- | :---
| 1	| * | associate
| 2	| * | edit
| 3	| * | manage
| 4	| *	| create_message
| 5	| * | message
| 6	| * | register
| 7	| * | register_unregister
| 8	| *	| subject
| 9	| * | translate
| 10 | * | view
| 50 | * | reply
| 51 | * | post

Theoretically, the concept of a security level is not difficult to comprehend.  However, as can be seen by looking at the table above, it appears that the LMS Legacy concept of security level contains mixed metaphors.  The items in the list don't all appear to be directly related.

### Default Object Rights

Default Object Rights are the rights that a user or group of users can have for an object or object group in the Learning application.
These can be accessed in Administration -> Security -> Default Object Rights 
![Default Object Rights](images/lms.legacy.default.object.rights.png)

These are different from Security Group access rights as those involve pages/input controls or section of a page. The object groups (enitites) are as follows
- Resources
- Roles
- Courses 
- Questions
- Certifications
- Reports
- Competencies
- Schedules

All these entities implement IHasEdObjectWithObjectAccess interface which gives them ability to query object rights (permissions) during page load. For default object rights the access levels are view (read), modify (write) or complete access (delete).

#### Entity Relationship Diagram for Default Object Righs
![Security Db Schema](images/lms.legacy.default.object.rights.schema.png)

Following tables holds the data behind Default Object Rights

Ed_OBJECT_ACCESS : this table holds direct access data with ObjectId, UserId and access level.

ED_CLASS_ACCESS_DEFAULT:  this holds configuration (general/personal) access data. When OwnerId column has UserId value that is personal access data otherwise it is general access data.

The Entities (courses, schedules, certifications, competencies etc) while preparing list page queries joins the V_ED_OBJECT_ACCESS view to determine the access level for list items.

There is ObjectAccessPerPersonCache property in MainCacheManager that maintains permissions to all Ed_Objects. ObjectAccessPermission method (in MainCacheManager) is used to get all permissions when working with Ed_Objects. Also every Ed_Object has a Permission property (defined in Base) that uses ObjectAccessPermission method to get the right access level for the current user. 

## Miscellaneous Terms, Concepts, and Naming Conventions
- ACP = Access Control Parameter
- PN = Possibly Null

   - This suffix is used for database column and codebase variable names to denote that a particular value is nullable.
   - Example: `impersonationPersonNoPN`

- voa_class = ???
- Person Synchronization = ???


[1]: https://rally1.rallydev.com/#/196260866788/detail/userstory/201648650684?fdp=true
