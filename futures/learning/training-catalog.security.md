# Design Guidance: Training Catalog 

## Desirability
- Each resource should have well-defined access control requirements
- The access rights for each resource can be defined for each tenant.
- Ppermissions are assigned to users
- Resources are protected by access control lists (ACL)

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

## Design Proposal
Technically speaking, everything is dependent upon rights (legacy) or Permissions.  We don't necessarily need to know to which Security Groups a user belongs.  The whole point of Security Groups is to, indirectly, grant permissions to users.  Given this, there are two approaches that we can take when it comes to data management.

1. We can pull SecurityGroup, SecurityAccessRight, SecurityLevel, SecurityParameter data from the legacy database into the LMS Portal database and then perform the mappings and build up the Permissions from that.
1. We can ignore the legacy SecurityGroup data and calculate the user's SecurityAccessRights during the ETL process by iterating through all of the user's security groups.

### Rights - Data
| Access Right | Access Level | Parameter | BitMask 
| :--- | :--- | :--- | :--- 
| portal_training_catalog | View | - | 0x00000000000000000000000000000001

### Rights - Actions
| Access Right | Access Level | Parameter | BitMask 
| :--- | :--- | :--- | :--- 
| portal_training_catalog | View | submit_external_training_request | 0x00000000000000000000000000000001

Create multiple security matrices: Security Group, Security Roles, Users.

### Security Groups
| Right1 | G1 | G2 | G3 | ...
| :--- | :--- | :--- | :--- | :---
| 0001 | 0 | 1 | 1 | ...

| Group | R1 | R2 | R3 | ... | R126
| :--- | :--- | :--- | :--- | :--- | :---
| G1 | 0 | 1 | 1 | ... | 0

### Security Roles
| Right1 | R1 | R2 | R3 | ...
| :--- | :--- | :--- | :--- | :---
| 0001 | 0 | 1 | 1 | ...

### Users
| Right1 | R1 | R2 | R3 | ...
| :--- | :--- | :--- | :--- | :---
| 0001 | 0 | 1 | 1 | ...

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




## Appendix
### Resources

### Notes, errata
#### Show All Ratings View ???
According to Product Management, per an email thread on 03/30/2018, the "Show all ratings" link will transfer the user to the existing page in the legacy application.


[1]: https://developer.mozilla.org/en-US/docs/Mozilla/js-ctypes/js-ctypes_reference/UInt64
[2]: https://stackoverflow.com/questions/9643626/does-javascript-support-64-bit-integers
