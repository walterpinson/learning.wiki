# (M)EAN Stack (the M is silent)

## Introduction
The realm of technology seems to be divided into multiple parallel universes.  There are .NET developers, Java developers, Objective-C developers, and so on.  Each of these types of develoeprs has it's preferred associated platform or standard stack of technologies upon which to build solutions.  In the Angular world, the preferred stack is referred to as MEAN.

| Code | Product | Web Site
| :---: | :--- | :---
| M | MongoDB | https://www.mongodb.com/
| E | Express | https://expressjs.com/
| A | Angular | https://angular.io/
| N | Node.js | https://nodejs.org/en/

The primary purpsoe of user story [S48696](https://rally1.rallydev.com/#/196260866788/detail/userstory/197880349980?fdp=true) is to showcase two (2) different technology stacks to serve up the LMS Portal client application.  It's a bakeoff between the .NET stack and the (M)EAN stack.  Or, more acutely, a bakeoff between ASP.NET Core MVC and Node.js.  [NOTE: as MongoDB is absent from this solution, we drop the M and are left with the EAN stack.]

## Problems


### Localization (l10n) Support
### Multitenant Support
### Authentication (SSO)
#### Session Management
![Starting Point](images/lms.s48696.node-cookies-start.png)

##### Initiating Login
![Before Logging In](images/lms.s48696.node-cookies-pre-login.png)

##### Login Complete
![After Logging In](images/lms.s48696.node-cookies-post-login.png)

### Logout (SLO)
#### Session Management
![After Logging Out](images/lms.s48696.node-cookies-logout.png)

## Solutions

## Appendix
### Resources
| Title | Description | URL
| :--- | :--- |:---
| | |