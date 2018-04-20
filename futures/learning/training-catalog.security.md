# Design Guidance: LMS Portal Security

## Desirability
The desired solution should have the following qualtities

- Each resource and action should have well-defined access control requirements
- Access control requirements for each resource and action can be defined, independently, for each tenant.
- Permissions are assigned to users indirectly via groups

## Design Proposal
### Overview
Technically speaking, everything is dependent upon rights (legacy) or Permissions.  We don't necessarily need to know to which Security Groups a user belongs.  The whole point of Security Groups is to, indirectly, grant permissions to users.  Given this fact, there are two approaches that we can take when it comes to data management.

1. **Ahead Of Time (AOT):** With this approach, permissions for each user are calculated at application startup. Then deltas are calcualated as changes in the legacy system occur.  All legacy access rights and security group associations for a particular tenant are pulled into the Portal environment via an ETL process.  Additionally, and perhaps separately, all security group associations for each user are pulled into the Portal environment via an ETL process.  Finally, the permissions for each user are calculated based on the supporting data.
1. **Just In Time (JIT):**  With this approach, permissions for each user are not calculated until they are needed. All legacy access rights and security group associations for a particular tenant are pulled into the Portal environment via an ETL process. Additionally, and perhaps separately, all security group associations for each user are pulled into the Portal environment via an ETL process. Deltas to this underlyng supporting data are brought into the Portal environment as changes in the legacy system occur. It is not until a user's permissions are requested that they are calcuated.

There are obviously pros and cons to each of these approaches.  The next iteration of this document will detail those.  For now, it is represented that the JIT approach best serves the product.

### Algorithms & Data Structures
It has been determined that read performance is a priority for the authorization infrastrcuture.  Therefore, all data structures and algorithms have been chosen or crafted for their read-optimized characteristics. The target order of magnitude for algorithm performance is O(1) or constant performance.

Data structures are typically the gating factor in algorithm performance. For this reason, data structues were chosen that obviate the need for looping and nested looping. The idea is that the operations will have constant time complexity no matter how large the dataset. 

### Claims
Instead of using a 3-tuple, as the legacy system, we flatten this arrangement by 1 dimension into a 2-tuple.  We call this 2-tupple a claim.  A claim is comprised of an authorization scope and a privilege.  An authorization scope can be thought of as a priviledge namespace.  And each namespace has a set of privileges that can be assigned. The authorization scope is a 32-bit integer and the privilege is represented by a 32-bit bitmask. 

One the one hand this means that the number of privleges per authorization scope is limited to 32. However, we can represent 2<sup>32</sup> * 32 claims with just 8 bytes.  This is quite efficient.

There is a 1:1 mapping between each 3-tuple legacy acess right

```
<security_access_right, security_level, parameter>
```

and each claim.

The table below demonstrates this mapping.

| Access Right | Access Level | Parameter | Scope | Privilege (BitMask )
| :--- | :--- | :--- | :--- | ---:
| portal_training_catalog | View | - | 1| 0x0000000000000000<br>0000000000000001


### Claims Matrices
At any given moment, each customer will be in a valid state as it relates to its security configuration. This design proposes that this state is represented in memory, for each customer, as security matrices: one for Security Groups and one for Security Roles.

The matrices are actually maps / dictionaries that provide key access to AccessControlEntrys. There is one AccessControlEntry per Claim.

```c#
public IDictionary<Guid, AccessControlEntry> AccessControlDictionary { get; set; }
```

The AccessControlEntry in turn contains dictionaries that provide key access to Group and Role flags that indicate association with the AccessControlEntry's Claim. This enables performant algorithms to associate and disassociate groups and roles to and from Claims.

```c#
public class AccessControlEntry
{
    public Claim Claim { get; set; }
    public IDictionary<int, bool> Groups { get; set; }
    public IDictionary<int, bool> Roles { get; set; }
}

```

If a Security Group is associated with a particular claim, the particular group flag at location will be set to true.

```c#
AccessControlEntry = AccessControlDictionary[ClaimId];
AccessControlEntry.Groups[groupId] = true;
```

The result is a matrix where each vertex, representing an association of a Claim and a Security Group, is a flag set to true whenever the association exists.

#### Security Groups
Each row of this table is representative of an AccessControlEntry.Groups dictionary.

| Claim | G1 | G2 | G3 | ...
| :--- | :--- | :--- | :--- | :---
| Claim_1 | 0 | 1 | 1 | ...


#### Security Roles
Each row of this table is representative of an AccessControlEntry.Roles dictionary.

| Claim | R1 | R2 | R3 | ...
| :--- | :--- | :--- | :--- | :---
| Claim_1 | 0 | 1 | 1 | ...

### Users
Each User has a collection of Security Groups to which it belongs.  A HashSet data structure is used to prevent duplicates in the groups collection.


### Legacy Rights to Permissions Mapping
| Right | Level | Parameter | AuthZ Scope | AuthZ Privilege
| :--- | :--- | :--- | :--- | :---
| portal_trainig_catalog | view | - | PortalTrainingCatalog | View
| portal_trainig_catalog | register | portal_training_catalog_register_schedule_waitinglist | PortalTrainingCatalog | register_schedule_waitinglist
| portal_trainig_catalog | register | portal_training_catalog_register_training_plan | PortalTrainingCatalog | register_training_plan
| portal_trainig_catalog | register | portal_training_catalog_register_training_waitinglist | PortalTrainingCatalog | register_training_waitinglist
| portal_trainig_catalog | view | portal_training_catalog_menu_categories | PortalTrainingCatalog | view_categories
| portal_trainig_catalog | view | portal_training_catalog_menu_suggested_training | PortalTrainingCatalog | view_suggested_training
| portal_trainig_catalog | view | portal_training_catalog_menu_most_popular | PortalTrainingCatalog | view_most_popular
| portal_trainig_catalog | view | portal_training_catalog_menu_new_training | PortalTrainingCatalog | view_new_training
| portal_trainig_catalog | view | portal_training_catalog_menu_programs | PortalTrainingCatalog | view_programs
| portal_trainig_catalog | view | portal_training_catalog_menu_classroom | PortalTrainingCatalog | view_classroom
| portal_trainig_catalog | view | portal_training_catalog_menu_online | PortalTrainingCatalog | view_online
| portal_trainig_catalog | view | portal_training_catalog_menu_in_waiting_list | PortalTrainingCatalog | view_in_waiting_list
| portal_trainig_catalog | view | portal_training_catalog_menu_waiting_for_approval | PortalTrainingCatalog | view_waiting_for_approval
| portal_trainig_catalog | view | portal_training_catalog_menu_registered | PortalTrainingCatalog | view_registered
| portal_trainig_catalog | view | portal_training_catalog_menu_self_enrollment | PortalTrainingCatalog | view_self_enrollment
| portal_trainig_catalog | view | portal_training_catalog_menu_training_coordinator_enrollment | PortalTrainingCatalog |view_training_coordinator_enrollment
| portal_trainig_catalog | view | portal_training_catalog_menu_virtual_classroom | PortalTrainingCatalog | view_virtual_classroom
| portal_trainig_catalog | view | portal_training_catalog_training_request | PortalTrainingCatalog | training_request
| portal_trainig_catalog | view | portal_training_catalog_menu_language | PortalTrainingCatalog | view_language


### API Scope Management
|AuthZ Scope | AuthZ Privilege | API Scope
| :--- | :--- | :---
| PortalTrainingCatalog | View | com.pf.lms.api/learning/learningactivity:read


## Training Catalog View
### UI Sections
#### General Page Elements
#### Catalog Filter
#### Catalog

### Actions
| View | Section | Action
| :--- | :--- | :---
| Training Catalog | Page | - Show grid view<br>- Show card view
| Training Catalog | Search | - Execute search
| Training Catalog | Catalog Filter | - Apply filter<br>- Reset Filter
| Training Catalog | Catalog | - Show page #<br>- Show # items per page
| Training Catalog | Catalog : Card | - Show details<br>- Close details<br>- Show item detail page
| Training Catalog | Catalog : Grid | - Show item detail page 


## Training Item Detail View
### UI Sections
#### Search Filter
#### Scheduled Learning Activity List
#### Ratings
#### Description
#### Continuing Education Units

### Actions
| View | Section | Action
| :--- | :--- | :---
| Training Detail | Search Filter | - Execute Search
| Training Detail | Schedule | - Register<br> - Re-Register<br> - Cancel Registration<br>- Add to Schedule Waitlist
| Training Detail | Ratings | - Show all ratings
| Training Detail | General | - Add to Learning Activity Waitlist

## Technical Constraints
- [Javascript does not have any support for 64-bit integers][2].  There is no UInt64, although it is in [draft][1].
- There is no security management interface in the portal.Security data synchronization is unidirectional (legacy => portal)

## Appendix
### Resources

### Notes, errata
#### Show All Ratings View ???
According to Product Management, per an email thread on 03/30/2018, the "Show all ratings" link will transfer the user to the existing page in the legacy application.


[1]: https://developer.mozilla.org/en-US/docs/Mozilla/js-ctypes/js-ctypes_reference/UInt64
[2]: https://stackoverflow.com/questions/9643626/does-javascript-support-64-bit-integers
