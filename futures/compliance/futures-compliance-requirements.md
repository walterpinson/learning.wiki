# Requirements: Compliance Management
## Overview
It's important to know what it is that customers want so that we can know what it is that we must build.  In this particular case, we want to understand the Compliance Management Subsystem requirements.  This was formerly referred to as skills processing.

Compliance Management, in the context of LMS, is concerned with requiring certain competencies and certifications of various employees, granting employees those competencies and certifications when they are earned, decertify employees when certain competencies and certifications expire, but also give the employees enough advance notice that they can take the necessary action so that their competencies and certifications can be renewed prior to expiration.  Of course there are other features but they each extend from this core set.

## Personas
The Compliance Management System is different things to different personas.  Each persona will have its own set of requirements.  There will likely be some overlap as certain requirements will apply for multiple personas.

It is important that all personas be identified in order that requirements gaps can be avoided.

| Persona | Description | Keep or Kill ???
| :--- | :--- | :---
| Employee | Works for the organization | 
| Supervisor | Employee who manages other employees | 
| System Administrator | Person who manages the LMS.  This is a non-employee
| Security Administrator | Person who manages LMS security configuration.  Can be employee or non-employee.
| Training Director | Person responsible for determining which training is required across an organizational footprint | 
| Trainer | Person who teaches a course | 
| Course Content Creator | Person responsible for add course content to the LMS | 
| External User | User who takes courses but is not an employee | 

The following are the result of a persona brainstorm.  They may yet make the cut

* Employees
* Managers
* Organizations
* Groups
* Organizational Units
* Roles
* System

## Requirements List
The output from the requirements brainstorm sessions and follow-up is captured here.  It is expected that these requirements will be rough  and that they will undergo continuous refactoring until they are ready to be made into proper user stories.

### User Requirements
This section reflects the requirements of various end users as it relates to their specific personas.

#### Persona: Employee
| ID | Requirement
| :--- | :---
| COM001 | Employees are notified prior to certification expiration.
| COM002 | Employees are able to specify the number of days notice they are given prior to certificate expiration.
| COM000 | Employees are unburdened from the required skills of an organization group when the Employees are moved out of that organization group.
| COM000 | Employees are required to acquire the skills of an organization group when the Employee is moved into that organization group.
| COM000 | Employees are certified or granted a competency as soon as they complete all of the necessary courses required for the certification or competency.

#### Persona: Supervisor
| ID | Requirement
| :--- | :---
| COM000 | Managers can see the real-time certification and competency statuses of their direct reports.

#### Persona: Trainer
| ID | Requirement
| :--- | :---
| | 

#### Persona: Training Director
| ID | Requirement
| :--- | :---
| COM000 | Training Director can cause a skill to be required of an organization or group.
| COM000 | Training Director can configure the lead-time for each certification expiration notification.
| COM000 | Training Director can configure the default lead-time for all certification expiration notifications.

#### Persona: External User (Student)
| ID | Requirement
| :--- | :---
| | 

### System Requirements
This section reflects the technical requirements of software and operations engineers, security managers, as well as environment-related technical constraints.

### Peoplefluent Requirements
This section reflects the requirements of the business.  These requirements will touch on things like new feature time to market, profit margins, the ability to sell the product in a bundle or stand-alone, etc.

## User Stories
### User Story: *Some feature description*
#### Story
* As a [ **PERSONA** ], 
* I would like to [ **FEATURE** ] 
* so that [ **BUSINESS VALUE** ].

#### Acceptance Criteria
##### AC1
* **Given** [ some context ],
* **When** [ some action is carried out ]
* **Then** [ a particular set of observable consequences should obtain ]

##### AC2
* **Given** [ some context ],
* **When** [ some action is carried out ]
* **Then** [ a particular set of observable consequences should obtain ]

#### Design Guidance
[ If there is any design guidance, it goes here. ]

