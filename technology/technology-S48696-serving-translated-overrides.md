# Portal Client: Acquiring Translated Override Label Strings

### Contributors
| Name | Email | Github
| :--- | :--- | :---
| Milan Cihoric | milan.cihoric@peoplefluent.com | @walterpinson
| Walter Pinson | walter.pinson@peoplefluent.com | @pf-milan-cihoric

## Overview
### Translations Administration UI
The LMS application has a standard configuration that includes default label strings for all user interface elements.  The LMS Administation application allows users customize the application by overriding these default label strings.  Given that the application supports multiple languages, the user can override the default label strings for each of the deployed, supported languages.

![Translations Admin UI](images/lms.s48696.translations.legacy-ui.png)

### LMS Portal Ramifications
The NEW! LMS Portal must also support this level of customization, though the Portal will not include any administrative features.  This means that the Portal must allow the legacy Administration tooling to collect the data required to customize and translate the Portal label strings.

### Problem
The LMS Portal application's static resources are compiled at build-time and are served to the client's browser, based on preferred language.  The label string overrides are customer specific and, thus, dynamic.  

NOTE: It 
Though the LMS Portal application static resources are served to the 

#### How Dynamic Must We Be?
##### Totally Dynamic
We can be totally dynamic with label overrides.  By this, it is meant that the Portal application will display newly overriden label strings as soon as they are set by the user.

##### Session Dynamic
We can be dynamic at the session boundary.  By this, it is meant that the Portal application will check for label string overrides when users starts their session.  If the label strings are changed in the middle of a users session, those overrides won't be reflected in the user's experience until the user's next session.

## Recommended Approach
Completely idependent application with data synchronization.  One way.

### LMS Portal Client
The LMS Portal Client is a single page application (SPA). 

### Multitenancy
Seed the multitenant database.

### Default Data
Seed the default data in each customer's legacy database.

### One-Way Synchronization
### Data Consistency

### Data Synchronization

###
## Recommended Architecture
![LMS Portal Support Services Architecture](images/lms.s48696.architecture.client-support-services.png)

## Legacy Background

### Transations Database Schema
![Translations DB Schema](images/lms.s48696.translations.legacy-db-schema.png)

### Translations Query
![Translations DB Join](images/lms.s48696.translations.legacy-table-join.png)

### Translations Query Output
![Translations DB Query](images/lms.s48696.translations.legacy-description-table-output.png)

### Database Table Dependency Chain
![Description Dependencies](images/lms.s48696.translations.legacy-db-dependencies.png)


## Appendix
### Resources
| Name | Description
| :--- | :--- 
| [LMS-Translations][1] | The original documented analysis of the legacy translations feature.  The word doc is attached to user story [S48695][1]


[1]: https://rally1.rallydev.com/#/196260866788d/detail/userstory/197880348204