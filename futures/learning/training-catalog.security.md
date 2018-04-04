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
