# Research: Legacy Security Utilization

**April 2018**

### Contributors

| Name          | Email                          | GitHub            |
| :------------ | :----------------------------- | :---------------- |
| Milan Cihoric | milan.cihoric@peoplefluent.com | @pf-milan-cihoric |
| Eric Davis    | eric.davis@peoplefluent.com    | @eric-davis       |
| Sachin Kumar  | sachin.kumar@peoplefluent.com  | @skdhatarwal      |
| Walter Pinson | walter.pinson@peoplefluent.com | @walterpinson     |

## Table of Contents

1.  Introduction
1.  [Findings](#findings)
1.  Data Collection
    1. [Number of rights per group](#number-of-rights-per-group)
        1. [Description](#number-of-rights-per-group-description)
        1. [Query](#number-of-rights-per-group-query)
    1. [Number of groups customer vs system](#number-of-groups-customer-vs-system)
        1. [Description](#number-of-groups-customer-vs-system-description)
        1. [Query](#number-of-groups-customer-vs-system-query)
    1. [Distribution of access rights over the security groups](#distribution-of-access-rights-over-the-security-groups)
        1. [Description](#distribution-of-access-rights-over-the-security-groups-description)
        1. [Query](#distribution-of-access-rights-over-the-security-groups-query)
    1. [Usage of training catalog menu items](#usage-of-training-catalog-menu-items)
        1. [Description](#usage-of-training-catalog-menu-items-description)
        1. [Query](#usage-of-training-catalog-menu-items-query)
    1.  [Number of users per security group](#number-of-users-per-security-group)
        1.  [Description](#number-of-users-per-group-description)
        1.  [Query](#number-of-users-per-group-query)
        1.  [Results](#number-of-users-per-group-results)
    1.  [Security groups and access rights along with max level](#security-groups-and-access-rights-along-with-max-level)
        1.  [Description](#securityGroup-with-accessright-and-levels-description)
        1.  [Query](#securityGroup-with-accessright-and-levels-query)
    1.  [Security parameters with security groups](#security-parameters-with-security-groups)
        1.  [Description](#security-parameters-with-security-groups-description)
        1.  [Query](#security-parameters-with-security-groups-query)
    1.  [Security levels not being used in any security group](#security-levels-not-being-used-in-security-groups)
        1.  [Description](#security-levels-not-being-used-in-security-groups-description)
        1.  [Query](#security-levels-not-being-used-in-security-groups-query)
        1.  [Results](#security-levels-not-being-used-in-security-groups-results)
1.  Appendices
    1.  [Appendix 1: Query Results](#appendix-1)
    2.  [Appendix 2: Resources](#appendix-2)

## Introduction

This document is a deliverable assocated with the user story, [S48988][1] LMS Security - Research and Document How Customers Are Using Security Rights. As can be gleaned from the title, the result of this work should yield the knowledge of how key customers are using the Legacy LMS authorization mechanisms and whether or not there are any anomolous or out-of-band use cases.

This work builds upon and extends the work done in user story, [S48975 Research 1](legacy.s48975.security-research) and [S48975 Research 2](security-research-milan).

## Findings
System defined groups can't be assigned to users directly but they are assigned to them based on other user properties/state in sytem (everyone, branch manager ...).
It seems that some of these system groups (Everyone, Unknown) has couple or no access rights, what raise the question what is the purpose of predefined groups. [Check data](#number-of-rights-per-group)  

In context of previous discovery it seems that customers might have need to tighten rights on system predefined groups and create counterpart for these to allow more acccess to other users. This use case might be responsible for security groups additions. [Check data](#number-of-groups-customer-vs-system)

It seems that administration related access rights are used in small number of groups as opposed to portal and trainig rights that are more distributed acrross groups. It is notable that many of the access rights are not associated to any of the system groups.
[Check data](#distribution-of-access-rights-over-the-security-groups)

It seems that clients are hiding some menu items for certain security groups and show it for others. Not sure what is the security/business reason for this.
[Check data](#usage-of-training-catalog-menu-items)

In customer data analysis majorty of users are associated to one (Learner Internal) security Group. Customers implmentations are not making use of system defined (dynamic groups). They have their own user defined groups which allow them to better control the user associations manually along with access rights associations
[Check data](#number-of-users-per-security-group)

In database each access right has possible level (view, edit, manage etc.) records depending on the level selected while associating the access right to security group. For example manage level will include view and edit level records in SecurityGroup_SecurityLevel table as well. there is an order of precedence so if access right is given manage level it will apply to view and edit level. query is only showing max level configured for the access right for a particular group. [Check data](#security-groups-and-access-rights-along-with-max-level)

All security parameters logical names are accessright + level + parametername. So parameters are level specific that means parameters have been made flat in terms of hierarchy in their logical name.
[Check data](#security-parameters-with-security-groups)

Some of the security levels are not used in security group associations. for example 'administration_notification' security access right has 'create_message' level but in customer database it is associated with 'manage' level.
[Check data](#security-levels-not-being-used-in-security-groups)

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

### Question: How many parameters are assigned to SecurityAccessRights?

The vast majority of the Security Access Rights have but a single associated Security Parameter. A small number of them have more than one; with 15 being the maximum number of Security Parameters for any one Security Access Right.

#### Query

```sql
SELECT SecurityAccessRightNo, SecurityLevelNo, count(SecurityParameterNo) AS 'Count'
FROM [dbo].[SecurityParameter]
GROUP BY SecurityAccessRightNo, SecurityLevelNo
ORDER BY 'Count' DESC
```

#### Results

| SecurityAccessRight | SecurityLevel | Parameter<br>Count | Repeating<br>Row |
| :-----------------: | :-----------: | :----------------: | :--------------: |
|          -          |       -       |         15         |        -         |
|          -          |       -       |         7          |        -         |
|          -          |       -       |         6          |        2         |
|          -          |       -       |         5          |        2         |
|          -          |       -       |         4          |        2         |
|          -          |       -       |         3          |        -         |
|          -          |       -       |         2          |        4         |
|          -          |       -       |         1          |        35        |

### Number of users per security group

#### <a id='number-of-users-per-group-description' aria-hidden='true'>Description</a>

Getting the list of security groups (not system defined) with number of users associated to them.

#### <a id='number-of-rights-per-group-query' aria-hidden='true'>Query</a>

```SQL
 select ms.StringData as SecurityGroupName, count(sgp.PersonNo) NumberOfPersons
 from dbo.SecurityGroup_Person sgp
 Join dbo.SecurityGroup sg on sg.SecurityGroupNo = sgp.SecurityGroupNo
 Join dbo.MediumStrings ms on ms.StringNo = sg.SecurityGroupNo
 where ms.LanguageNo = 4
 and sg.IsDeletable = 1
 group by sgp.SecurityGroupNo, ms.StringData order by 2 desc
```

#### <a id='number-of-users-per-group-results' aria-hidden='true'>Results</a>

Only top 10 records are displayed from the query result.

|    SecurityGroupName     | NumberOfPersons |
| :----------------------: | :-------------: |
|     Learner Internal     |      63562      |
|  Intermountain Reports   |       878       |
|   Content Preview Only   |       373       |
| Intermountain Instructor |       308       |
|   Training Coordinator   |       144       |
|        Registrar         |       106       |
|     Content Creator      |       25        |
|      Reports Admin       |        6        |
|       System Admin       |        5        |
|      Content Admin       |        5        |

### Security groups and access rights along with max level

#### <a id='securityGroup-with-accessright-and-levels-description' aria-hidden='true'>Description</a>

This query gets the security groups and associated access rights.

#### <a id='securityGroup-with-accessright-and-levels-query' aria-hidden='true'>Query</a>

```SQL
 select sg.SecurityGroupNo, ms.StringData as SecurityGroupName, sr.LogicalName as SecurityAccessRight, sl.LogicalName As SecurityLevel
 from dbo.SecurityGroup sg
 Join dbo.V_SecurityGroup_SecurityAccessRightLevel vssr on sg.SecurityGroupNo = vssr.SecurityGroupNo
 Join dbo.SecurityAccessRight sr on sr.SecurityAccessRightNo = vssr.SecurityAccessRightNo
 Join dbo.SecurityLevel sl on sl.SecurityLevelNo = vssr.SecurityLevelNo
 Join dbo.MediumStrings ms on ms.StringNo = sg.SecurityGroupNo
 where ms.LanguageNo = 4
 order by 2
```

### Security parameters with security groups

#### <a id='security-parameters-with-security-groups-description' aria-hidden='true'>Description</a>

Getting security parameters for each security group.

#### <a id='security-parameters-with-security-groups-query' aria-hidden='true'>Query</a>

```SQL
select sg.SecurityGroupNo, ms.StringData as SecurityGroupName, sp.LogicalName SecurityParameter from dbo.SecurityGroup_SecurityParameter sgsp
Join dbo.SecurityGroup sg on sg.SecurityGroupNo = sgsp.SecurityGroupNo
Join dbo.MediumStrings ms on ms.StringNo = sg.SecurityGroupNo
Join dbo.SecurityParameter sp on sp.SecurityParameterNo = sgsp.SecurityParameterNo
where ms.LanguageNo = 4
order by 2
```

### Security levels not being used in any security group

#### <a id='security-levels-not-being-used-in-security-groups-description' aria-hidden='true'>Description</a>

Getting security levels and which are not being used any securit group

#### <a id='security-levels-not-being-used-in-security-groups-query' aria-hidden='true'>Query</a>

```SQL
  select vsarl.LogicalName SecurityLevel, sar.LogicalName SecurityAccessRight,  isnull(sg.LogicalName,'') SecurityGroupName
 from dbo.V_SecurityAccessRightLevel vsarl
 LEFT JOIN dbo.SecurityAccessRight sar on vsarl.SecurityAccessRightNo = sar.SecurityAccessRightNo
 LEFT JOIN dbo.V_SecurityGroup_SecurityAccessRightLevel vssr on vssr.SecurityLevelNo = vsarl.SecurityLevelNo
	and vssr.SecurityAccessRightNo = vsarl.SecurityAccessRightNo
 LEFT JOIN dbo.SecurityGroup sg on sg.SecurityGroupNo = vssr.SecurityGroupNo
 where vsarl.LogicalName in ('create_message',
'message',
'subject',
'reply',
'post')
```

#### <a id='security-levels-not-being-used-in-security-groups-results' aria-hidden='true'>Results</a>

| SecurityLevel  |     SecurityAccessRight     | SecurityGroupName |
| :------------: | :-------------------------: | :---------------: |
| create_message | administration_notification |                   |
|     reply      |      portal_community       |                   |
|      post      |      portal_community       |                   |

#### Conclusion

## Appendices

### <a id='appendix-1' aria-hidden='true'>Appendix 1: Query Results</a>
* [Standard Bank](https://github.com/PeopleFluent/lms-docs/blob/master/current-state-analysis/legacy-security-utilization-data/StandardBank.xlsx)
* [Intermountain Health](https://github.com/PeopleFluent/lms-docs/blob/master/current-state-analysis/legacy-security-utilization-data/IntermountainHealth.xlsx)
* [Waste Management](https://github.com/PeopleFluent/lms-docs/blob/master/current-state-analysis/legacy-security-utilization-data/WasteManagement.xlsx)

### <a id='appendix-2' aria-hidden='true'>Appendix 2: Resources</a>
* [S48988 - DEV: LMS Security - Research and Document how Customers are using Security (rights)](https://rally1.rallydev.com/#/196260866788u/detail/userstory/201703541668?fdp=true)