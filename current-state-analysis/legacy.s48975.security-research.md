# Research:  Legacy Security Implementation

## Concepts

### Rights & Levels
1. What is a security access right?
1. What is a security access level?
1. What is the logical relationship between rights and levels?

#### Security Access Rights

#### Security Access Levels

#### Intended Use

### Organizational Unit

### Security Role

### Security Group

## Entities

| Name | Description
| :--- | :---
| Person | One person object for each LMS user
| User | Included for portal support

## Entity Relationship Diagram
![Security Db Schema](images/lms.legacy.security.schema.png)

### What's Missing
- SecurityRole
- SecurityLevel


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