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
1. Findings
1. Data Collection
    1. Question 1
        1. Description
        1. Query
        1. Results
    1. Question 2
        1. Description
        1. Query
        1. Results
1. Appendices
    1. Appendix 1: Resources

## Introduction
This document is a deliverable assocated with the user story, [S48988][1] LMS Security - Research and Document How Customers Are Using Security Rights.  As can be gleaned from the title, the result of this work should yield the knowledge of how key customers are using the Legacy LMS authorization mechanisms and whether or not there are any anomolous or out-of-band use cases.

This work builds upon and extends the work done in user story, [S48975 Research 1](legacy.s48975.security-research) and [S48975 Research 2](security-research-milan).

## Findings
## Data Collection
### Question: How many parameters are assigned to SecurityAccessRights?
The vast majority of the Security Access Rights have but a single associated Security Parameter.  A small number of them have more than one; with 15 being the maximum number of Security Parameters for any one Security Access Right.

#### Query
```sql
SELECT SecurityAccessRightNo, SecurityLevelNo, count(SecurityParameterNo) AS 'Count'
FROM [ed_wm].[dbo].[SecurityParameter]
GROUP BY SecurityAccessRightNo, SecurityLevelNo
ORDER BY 'Count' DESC
```

#### Results
| SecurityAccessRight | SecurityLevel | Parameter<br>Count | Repeating<br>Row
| :---: | :---: | :---: | :---:
| - | - | 15 | -
| - | - | 7 | -
| - | - | 6 | 2
| - | - | 5 | 2
| - | - | 4 | 2
| - | - | 3 | -
| - | - | 2 | 4
| - | - | 1 | 35

#### Conclusion


## Appendices
### Appendix 1: Resources


[1]: https://rally1.rallydev.com/#/196260866788u/detail/userstory/201703541668?fdp=true
