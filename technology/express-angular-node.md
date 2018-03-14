# Serving Portal Client with (M)EAN Stack

## Introduction
### A Tale of Two Technology Stacks
The realm of technology seems to be divided into multiple parallel universes.  There are .NET developers, Java developers, Objective-C developers, and so on.  Each of these types of develoeprs has it's preferred associated platform or standard stack of technologies upon which to build solutions.  In the Angular world, the preferred stack is referred to as MEAN.

| Code | Product | Web Site
| :---: | :--- | :---
| M | MongoDB | https://www.mongodb.com/
| E | Express | https://expressjs.com/
| A | Angular | https://angular.io/
| N | Node.js | https://nodejs.org/en/

The primary purpsoe of user story [S48696][1] is to showcase two (2) different technology stacks to serve up the LMS Portal client application.  It's a bakeoff between the .NET stack and the (M)EAN stack.  Or, more acutely, a bakeoff between ASP.NET Core MVC and Node.js.

[*NOTE: As MongoDB is absent from this solution, we drop the M and are left with the EAN stack.*]

### Problems to Solve
User story [S48696][1] seeks to demonstrate the use of back-end web server technology to serve a SPA client application (1) with the correct locale, given the user's preferences; (2) for the right tenent, given the user's context; (3) for only those user's who have been authenticated and authorized to access the SPA client application. In essense, the solution must address the following problems:

1. Localization (l10n)
2. Multitenancy
3. Authentication

Each technology stack approaches these problems in a slightly different manner.

## Localization (l10n) Support
At build time, multiple versions of the static SPA distribution assets are created; one for each language/locale.  This repository `/dist` folder looks as follows.

```console
hugo@boss:~/dev/lms-www-portal/dist$ ls -ld
total 0
drwxr-xr-x   5 hugo  staff  160 Mar  2 18:00 .
drwxr-xr-x  25 hugo  staff  800 Mar 13 20:39 ..
drwxr-xr-x  18 hugo  staff  576 Mar  2 17:58 en-US
drwxr-xr-x  18 hugo  staff  576 Mar  2 18:00 es-ES
drwxr-xr-x  18 hugo  staff  576 Mar  2 17:59 fr-CA
```



## Multitenant Support
## Authentication (SSO)
### Session Management
![Starting Point](images/lms.s48696.node-cookies-start.png)

#### Initiating Login
![Before Logging In](images/lms.s48696.node-cookies-pre-login.png)

#### Login Complete
![After Logging In](images/lms.s48696.node-cookies-post-login.png)

## Logout (SLO)
### Session Management
![After Logging Out](images/lms.s48696.node-cookies-logout.png)

## Perceived Advantages


## Appendix
### Resources
| Title | Description | URL
| :--- | :--- |:---
| | |


[1]: https://rally1.rallydev.com/#/196260866788/detail/userstory/197880349980?fdp=true
