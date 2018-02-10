# Compliance Management: API Interface Design

The purpose of this document is to define the Application Programming Interfaces for the Compliance Management Subsystem.

*NOTE: This is a working document and everything is subject to change either upon the introduction of new information or better understanding of existing information.*

## Mulitenancy
Multitenancy is an internal Peoplefluent business requirement.  Multitenancy allows for a single code-base and a single deployment; both of which are in line with Twelve-Factor.

As such, this design assumes the existence of a /customer API endpoint that can be used to provision new customers, retrieve customer information and update customers.

## Root Level Interface Endpoints

The domain / baseUrl of each of these interface endpoints would be something like the following:

* http://compliance.peoplefluent.net/api/v1
* http://cms.peoplefluent.net/api/v1

These are the high-level endpoints:

| Route | Description
| :--- | :---
| /persons | Supports operations on persons. Persons are the primary first-class citizen of the compliance management subsystem.
| /certifications | Supports operations on certifications.  Certifications are first-class citizens of the compliance management subsystem.
| /competencies | Supports operations on competencies. Competencies are first-class citizens of the compliance management subsystem.
| /organizations | Supports operations on organizations. Organizations are bit players in the compliance management subsystem.
| /organizationalunits | Supports operations on organizational units.  Organizational units are bit players in the compliance management subsystem.
| /roles | Supports operations on roles.  Roles are bit players in the compliance management subsystem.

## Interface Details

### /certifications
| Route | Operation | Description
| :--- | :--- | :---
| /certifications | POST | Create a new certification
| | GET | Retrieve collection of all certifications
| /certifications/:id | GET | Retrieve full certification details
| | PUT | Modify a certification's details
| | DELETE | Remove (or archive) a certification
| /certifications/:id/organizations | GET | Retrieve all organizations for which the given certification is required.
| | POST | Make the given certification a requirement for the posted organization