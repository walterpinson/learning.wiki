# Research: Legacy Security Utilization

**April 2018**
### Contributors
| Name | Email | GitHub
| :--- | :--- | :---
| Milan Cihoric | milan.cihoric@peoplefluent.com | @pf-milan-cihoric
| Eric Davis | eric.davis@peoplefluent.com | @eric-davis
| Sachin Kumar | sachin.kumar@peoplefluent.com | @skdhatarwal
| Walter Pinson | walter.pinson@peoplefluent.com | @walterpinson

## Table of Contents
1. Introduction
1. [Findings](#findings)
1. Data Collection
    1. [Number of rights per group](#number-of-rights-per-group)
        1. [Description](#number-of-rights-per-group-description)
        1. [Query](#number-of-rights-per-group-query)
        1. Results
    1. [Number of groups customer vs system](#number-of-groups-customer-vs-system)
        1. [Description](#number-of-groups-customer-vs-system-description)
        1. [Query](#number-of-groups-customer-vs-system-query)
        1. Results
    1. [Distribution of access rights over the security groups](#distribution-of-access-rights-over-the-security-groups)
        1. [Description](#distribution-of-access-rights-over-the-security-groups-description)
        1. [Query](#distribution-of-access-rights-over-the-security-groups-query)
        1. Results
    1. [Usage of training catalog menu items](#usage-of-training-catalog-menu-items)
        1. [Description](#usage-of-training-catalog-menu-items-description)
        1. [Query](#usage-of-training-catalog-menu-items-query)
        1. Results
1. Appendices
    1. Appendix 1: Resources

## Introduction
This document is a deliverable assocated with the user story, [S48988][1] LMS Security - Research and Document How Customers Are Using Security Rights.  As can be gleaned from the title, the result of this work should yield the knowledge of how key customers are using the Legacy LMS authorization mechanisms and whether or not there are any anomolous or out-of-band use cases.

This work builds upon and extends the work done in user story, [S48975 Research 1](legacy.s48975.security-research) and [S48975 Research 2](security-research-milan).

## Findings
System defined groups can't be assigned to users directly but they are assigned to them based on other user properties/state in sytem (everyone, branch manager ...).
It seems that some of these system groups (Everyone, Unknown) has couple or no access rights, what raise the question what is the purpose of predefined groups. [Check data](#number-of-rights-per-group)  

In context of previous discovery it seems that customers might have need to tighten rights on system predefined groups and create counterpart for these to allow more acccess to other users. This use case might be responsible for security groups additions. [Check data](#number-of-groups-customer-vs-system)

It seems that administration related access rights are used in small number of groups as opposed to portal and trainig rights that are more distributed acrross groups. It is notable that many of the access rights are not associated to any of the system groups.
[Check data](#distribution-of-access-rights-over-the-security-groups)

It seems that clients are hiding some menu items for certain security groups and show it for others. Not sure what is the security/business reason for this.
[Check data](#usage-of-training-catalog-menu-items)
## Data Collection

### Number of rights per group
#### <a id='number-of-rights-per-group-description' aria-hidden='true'>Description</a>
Getting the list of security groups with number of access rights assignd to them. Security group is represented by logical name or its id. System (predefined) groups are marked with `*`. 
#### <a id='number-of-rights-per-group-query' aria-hidden='true'>Query</a>
```SQL
SELECT  
CASE sg.IsDeletable
    WHEN 0 THEN '*' --prefix for system group
    ELSE ''
END + isnull(sg.LogicalName,sg.Id) AS SecurityGroup,
count ( distinct sgsl.SecurityAccessRightNo) AS NumberRights
FROM dbo.SecurityGroup_SecurityLevel sgsl
LEFT JOIN dbo.SecurityGroup_SecurityParameter sgsp ON sgsl.SecurityGroupNo = sgsp.SecurityGroupNo AND 
sgsl.SecurityAccessRightNo = sgsp.SecurityAccessRightNo AND 
sgsl.SecurityLevelNo = sgsp.SecurityLevelNo
LEFT JOIN dbo.SecurityGroup sg ON sgsl.SecurityGroupNo = sg.SecurityGroupNo
LEFT JOIN dbo.SecurityAccessRight sar ON sgsl.SecurityAccessRightNo = sar.SecurityAccessRightNo
GROUP BY 
CASE sg.IsDeletable
    WHEN 0 THEN '*'
    ELSE ''
END + isnull(sg.LogicalName,sg.Id)
ORDER BY SecurityGroup

```

#### Number of groups customer vs system
#### <a id='number-of-groups-customer-vs-system-description' aria-hidden='true'>Description</a>
Getting the number of customer defined and system security groups.
#### <a id='number-of-groups-customer-vs-system-query' aria-hidden='true'>Query</a>
```SQL
SELECT  
COUNT(CASE sg.IsDeletable WHEN 1 THEN 1 ELSE null END) AS NumberOfCustomerSecurityGroups,
COUNT(CASE sg.IsDeletable WHEN 0 THEN 1 ELSE null END) AS NumberOfSystemSecurityGroups
FROM dbo.SecurityGroup sg 
```

#### Distribution of access rights over the security groups
#### <a id='distribution-of-access-rights-over-the-security-groups-description' aria-hidden='true'>Description</a>
Getting the number of security groups that are including specific combination of access right, access level and parameter. For readability these three components in result are separated by `--`
#### <a id='distribution-of-access-rights-over-the-security-groups-query' aria-hidden='true'>Query</a>
```SQL
SELECT  
sar.LogicalName + ' -- ' + isnull(sl.LogicalName,'') + ' -- ' + isnull(sp.LogicalName,'') AS "AccRight - AccLevel - Parameter", 
COUNT(sgsl.SecurityAccessRightNo) AS TotalNumberOfGroupsContainingThis,
COUNT(CASE sg.IsDeletable WHEN 1 THEN 1 ELSE null END) AS NumberOfCustomerDefinedGroupsContainingThis,
COUNT(CASE sg.IsDeletable WHEN 0 THEN 1 ELSE null END) AS NumberOfSystemGroupsContainingThis
FROM 
dbo.SecurityAccessRight sar 
LEFT JOIN dbo.SecurityGroup_SecurityLevel sgsl ON sgsl.SecurityAccessRightNo = sar.SecurityAccessRightNo
LEFT JOIN dbo.SecurityGroup_SecurityParameter sgsp ON sgsl.SecurityGroupNo = sgsp.SecurityGroupNo AND 
sgsl.SecurityAccessRightNo = sgsp.SecurityAccessRightNo AND 
sgsl.SecurityLevelNo = sgsp.SecurityLevelNo
LEFT JOIN dbo.SecurityGroup sg ON sgsl.SecurityGroupNo = sg.SecurityGroupNo
LEFT JOIN dbo.SecurityLevel sl ON sgsl.SecurityLevelNo = sl.SecurityLevelNo
LEFT JOIN dbo.SecurityParameter sp ON sgsp.SecurityParameterNo = sp.SecurityParameterNo
GROUP BY sar.LogicalName + ' -- ' + isnull(sl.LogicalName,'') + ' -- ' + isnull(sp.LogicalName,'')
-- HAVING COUNT(CASE sg.IsDeletable WHEN 0 THEN 1 ELSE null END) = 0
ORDER BY "AccRight - AccLevel - Parameter"
```

#### Usage of training catalog menu items
#### <a id='usage-of-training-catalog-menu-items-description' aria-hidden='true'>Description</a>
Getting the number of times that menu items are used accross groups. If all items are repeated same number of times it would mean that customers do not limit filtering capabilities  for their users. 
#### <a id='usage-of-training-catalog-menu-items-query' aria-hidden='true'>Query</a>
```SQL
SELECT sp.LogicalName, count(sgsp.SecurityParameterNo) FROM dbo.SecurityParameter sp 
LEFT JOIN dbo.SecurityGroup_SecurityParameter sgsp ON sgsp.SecurityParameterNo = sp.SecurityParameterNo WHERE sp.LogicalName LIKE '%menu%'
GROUP BY sp.LogicalName
```
## Appendices
### Appendix 1: Resources


[1]: https://rally1.rallydev.com/#/196260866788u/detail/userstory/201703541668?fdp=true
