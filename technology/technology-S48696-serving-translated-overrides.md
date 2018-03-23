# Portal Client: Translated Override Label Strings

**March 2018**
### Contributors
| Name | Email | GitHub
| :--- | :--- | :---
| Walter Pinson | walter.pinson@peoplefluent.com | @walterpinson
| Milan Cihoric | milan.cihoric@peoplefluent.com | @pf-milan-cihoric


## Overview
### Translations Administration UI
The LMS application has a standard configuration that includes default label strings for all user interface elements.  The LMS Administation application allows users customize the application by overriding these default label strings.  Given that the application supports multiple languages, the user can override the default label strings for each of the deployed, supported languages.

> Located at Administration>Settings>Globalization.

![Translations Admin UI](images/lms.s48696.translations.legacy-ui.png)

### LMS Portal Ramifications
The NEW! LMS Portal must also support this level of customization, though the Portal will not include any administrative features.  This means that the Portal must allow the legacy Administration tooling to collect the data required to customize and translate the Portal label strings.

### Problem
The LMS Portal application's static resources are compiled at build-time and are served to the client's browser, based on preferred language.  The label string overrides are customer specific and, thus, dynamic.  

#### How Dynamic Must We Be?
##### Totally Dynamic
Label string overrides can be totally dynamic.  By this, it is meant that the Portal application will display newly overriden label strings as soon as they are set by the user.

##### Session Dynamic
Label string overrides can be dynamic at the session boundary.  By this, it is meant that the Portal application will check for label string overrides when users starts their session.  If the label strings are changed in the middle of a users session, those overrides won't be reflected in the user's experience until the user's next session.

## Recommended Approach
There is no requirement to be totally dynamic.  It is acceptable that translated custom labels are refreshed at the begining of each user session.  Given the requirement, there are two possible approaches.

1. Prepare static resources containing localized custom strings to be served by the web server.
1. Client application pulls the localized custom strings dynamically from an API.

It has been determined that producing static string resources is not the best approach. Given the LMS architectue and frameworks, this approach requires a higher level of effort than does the dynamic string API solution.  Therefore, the dynamic string API approach is recommended.

### Static String Resource
When a user makes a request for the LMS Portal SPA, the back-end web server application identifies the user's tenant and preferred language.  With this information the back-end web application can obtain the override strings and package them into a JSON file to be served to the client.

### Dynamic String API (Recommended)
When the client application is initially served to the user agent, it makes a call to an API endpoint to retrieve the localized custom label override strings.  This will be done in the client initialization code.  From that point, prior to rendering each view, the application would check the cached resource to determine whether or not there was an override for each label.

## Recommended Architecture
![LMS Portal Support Services Architecture](images/lms.s48696.architecture.client-support-services.png)

### LMS Portal Client
The LMS Portal Client consists of a single page application (SPA) supported by a back-end web server.  The back-end web server has the following responsibilities:

1. Facilitate SSO and SLO
1. Support multitenancy
1. Support localization
    1. Serve localized SPA
    1. Serve localized static resoruces
1. Host support services (direct or proxy)

The LMS Portal client and all supporting services are designed in such a way that there is no direct dependency on legacy data stores.  This means that the new data stores can support multitenancy.  This also means that the client application and back-end services have no direct integration with the legacy database and are, thus, the design of those systems suffers from no legacy constraints.

### LMS Support Translation Service
Given a customer / tenant identifier and a language identifier, the custom translation service will respond with a JSON payload containing all of the overrides for the client application.

#### API Signature
```curl
curl 
-H "Authorization: Bearer <oauth_token>" \
-H "Accept: application/json" \
-H "Accept-Langauge: en-US" \
GET https://localhost:5002/api/customstrings
```

- The tenant ID is gleaned from the authentication token passed with the request.
- The locale is either gleaned from the authentication token or the Accept-Language header.

#### Response Payload

```json
[
    {
        "key": "login:username",
        "text": "Enter user name:"
    },
    {
        "key": "login:password",
        "text": "Enter password:"
    },
    {
        "key": "login:button",
        "text": "Login!"
    }
]
```

### Data Considerations
Sticking with the DDD, domain driven approach, a CustomString entity might look like the following:

```c#
public interface CustomString
{
    Guid Id { get; set; }
    string Key { get; set; }
    string Locale { get; set; }
    string Text { get; set; } 
}
```

Serialized to a DynamoDB table, the CustomString documents may look like the following:

| Id | Key | Locale | Text
| :--- | :--- | :---: | :---
| b6eb5db6-{guid} | 'login:username' | 'en-US' | 'Enter user name:'
| af809d76-{guid} | 'login:username' | 'en-CA' | 'Enter user name \'eh'
|fbdd8908-{guid} | 'login:username' | 'en-AU' | 'Oi! Enter user name, mate'

#### Scope of Data
The legacy portal stores all translated strings in the database.  The legacy `SystemTranslation` table includes colums for both `DescriptionNo` and `OriginalDescriptionNo`.

The LMS Portal does not need to retain the same data set as the legacy portal. The LMS Portal design calls for the translation vendor to produce [XLIFF files][2]; which is an translation industry tooling standard format. These files are the data store for the original translations.  Therefore, the LMS Portal need only store translated customized lables in the opeational data store.  This approach has obvious advantages.

#### Administration
Administration features are outside the scope of the current release.  Therefore, the LMS Portal will rely on the legacy admin tooling to allow users to override the default labels / strings.  When a user overrides an LMS Portal string in the legacy admin user interface, a process will be kicked off to add or update a CustomString via the /customstrings API.

##### Customizable Elements
On the LMS Portal, there will be a lookup table that identifies every customizable translatable element.  This table will serve as the systeem of record for LMS Portal customizable strings.

<caption><small>CustomizeableElements</small></caption>

| Id | Key | Notes
| :--- | :--- | :---
| 674f78a9-ca3f-41de-8376-bd1dec16c94b | 'first:second:third' | Can put notes here if there are any.

A related table will have to be created in the legacy LMS database. [NOTE: I have left off administrative support columns for the sake of brevity.]

<caption><small>SystemTranslation_CustomizableElement</small></caption>

| SystemTranslationNo | CustomizableElementId
| :--- | :---
| 5988 | 674f78a9-ca3f-41de-8376-bd1dec16c94b

#### Data Synchronization (Half-Duplex)
Data related to this feature need only be synchronized one-way 

##### LMS Portal => Legacy
This data requires one-way synchronization from LmsPortalDB => LegacyDB.  Real-time synchronization is not necessary.  The only time data will be added to or removed from these tables is when the LMS Portal user inteface changes.  And that will require a new deployment.  So this data will only ever need to be sync'd during new version deployments that include user interface changes.  The synchronization of these tables should likely be made part of the LMS Portal deployment process.

##### Legacy => LMS Portal
When a user oveerrides the value of a localized string in the legacy admin application, that data must be immediately sent to the LMS Portal application. This can be achieved with a trigger and/or a stand-alone SSIS package.  The synchronization mechanism will have to `POST` or `PUT` to the /customstrings endpoint.

```curl
curl 
-H "Authorization: Bearer <oauth_token>" \
-H "Accept: application/json" \
-H "Content-Type: application/json" \
POST https://localhost/api/customstrings \
-d '{"key": "login:username", "locale": "en-US","text": "Enter user name:"}'
```

A `HEAD` call can be used to determine if the element has already been customized.

```curl
curl 
-H "Authorization: Bearer <oauth_token>" \
-H "Accept: application/json" \
-H "Accept-Langauge: en-US" \
HEAD https://localhost/api/customstrings/674f78a9-ca3f-41de-8376-bd1dec16c94b
```

If a string has already been customized, a `PUT` call be used to modify the existing customization.

```curl
curl 
-H "Authorization: Bearer <oauth_token>" \
-H "Accept: application/json" \
-H "Content-Type: application/json" \
-H "Accept-Langauge: en-US" \
PUT https://localhost/api/customstrings/674f78a9-ca3f-41de-8376-bd1dec16c94b \
-d '{"key": "login:username", "locale": "en-US","text": "Enter user name:"}'
```

#### Default Data / Seed Data
There will be no CustomStrings for new deployments.  Therefore the /customstrings API will return an empty collection given the new customer's tenant ID and language.  This will change as soon as the customer (or customer agent) begins to override default strings.

#### Multitenancy
This feature is multi-tenant-aware and, therefore, the persistence mechanism must also be.  Given the DDD approach this means that the feature design effort will yield an entity that will look similar to one of the following.

##### Tenant Referencing
```c#
public interface CustomString
{
    Guid Id { get; set; }
    string Key { get; set; }
    string Locale { get; set; }
    string Text { get; set; } 
    Guid CustomerId { get; set; }
}
```

##### Tenant Contained
```c#
public interface Customer
{
    Guid Id { get; set; }
    IList<CustomString> CustomStrings { get; set; }
}

public interface CustomString
{
    Guid Id { get; set; }
    string Key { get; set; }
    string Locale { get; set; }
    string Text { get; set; } 
}
```

The most appropriate design will be the one that best matches the typical user pattern.

## Legacy Background

### Transactions Database Schema
![Translations DB Schema](images/lms.s48696.translations.legacy-db-schema.png)

SystemTranslations define resources.
- SystemTranslationNo – this value is used as resource key and in code it is used like 
    ```c#
    GetTranslation("systemtranslation", "598")
    ```
    or like
    ```html
    <ed:Label runat="server" Text="$resources:systemtranslation, 598;systemtranslation, 1574" ></ed:Label>
    ```
    - Nice to have:
        - readable keys
        - context in which label is used 
- DescriptionNo	
    - references Discription table and value is the same as OriginalDescriptionNumber until customer add custom translation. 
    - After modification new record is created in Description table and this field will reference that id.
- Status is always 0
- OriginalDescriptionNo 
    – points to system predefined descriptions in Description table 
    – hopefully these are the same across databases.
- TranslationType – always 0 


### Translations Query
![Translations DB Join](images/lms.s48696.translations.legacy-table-join.png)

### Translations Query Output
When one language is customized following happens:
1. New record is added to DescriptionNumber table (e.g. with field No = 7208)
1. SystemTranslation table is updated DescriptionNo = 7208
1. New records are added to Description table (for every language) with DescriptionNo = 7208

![Translations DB Query](images/lms.s48696.translations.legacy-description-table-output.png)

### Database Table Dependency Chain
![Description Dependencies](images/lms.s48696.translations.legacy-db-dependencies.png)

Many other tables depend on this table and it is join table to Description. On my opinion, for our scope SystemTranslation is what we need to focus.

- `DescriptionNumber` is the key/join table
- `Description` contains the actual translations

## Appendix
### Resources
| Name | Description
| :--- | :--- 
| [LMS-Translations][1] | The original documented analysis of the legacy translations feature.  The word doc is attached to user story [S48695][1]


[1]: https://rally1.rallydev.com/#/196260866788d/detail/userstory/197880348204
[2]: https://en.wikipedia.org/wiki/XLIFF