# Research:  Legacy Security Implementation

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