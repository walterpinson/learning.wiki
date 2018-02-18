## APIs
### URL Structure

Organizationally, all APIs will be served from `api.shared-dev.pf-labs.net`.  The LMS APIs will be served from `api.shared-dev.pf-labs.net/lms`.

### Environments and Versioning
An example of a path for a particular API follows.<br>
`api.shared-dev.pf-labs.net/lms/lc1/ldq1us/learning/learningactivities`

The above example follows this pattern <br>
`<base_api_url>/<product>/<environment>/<database>/<subsystem>/<route>`

#### base_api_url
The base URL for all APIs is `api.shared-dev.pf-labs.net`.

#### product
`lms` is the product designation for the Learning Management System. 

#### environment
There are a number of deployment environments for LMS APIs.  The table below describes each.

| Environment | Symbol | Description
| :----| :----: | :------
| Control | c | Designation for developer control environment
| QA | q | Designation for the quality assurance test environment.

#### database
| Symbol | Description
| :----: | :------
| l | Designation for the LMS product

#### subystem
| Symbol | Description
| :----: | :------
| l | Designation for the LMS product

#### route
| Symbol | Description
| :----: | :------
| l | Designation for the LMS product
| c | Designation for the control environment
| q | Designation for the QA environment
| 

## Web Front Ends
### URL Structure

The LMS portal and other front-end web applications will be served from `lms.shared-dev.pf-labs.net`.





