# DynamoDB Suitability Analysis

## Overview
There is a user story, [S48580][1], in Rally that calls for determining the suitability of DynamoDB to support microservices developed under a DDD (Domain Driven Design) philosophy.

DDD leverages the repository pattern to introduce its concept of the *Repository*; which is the type of service that it uses to persist *Aggregated Root* types.  An Aggregated Root, according to DDD, is an entity type that contains (and hides) other *Enities*, *Value Types*, and *Services* and is the unit of persistence.

There are [four (4) primary types of NoSQL databases][3].
1. Key-Value Store
1. Document-based store
1. Column-based store
1. Graph-based store

Document-based NoSQL databases are generally suitable for supporting DDD efforts becuase they enable the direct persistence of in-memory objects without the need to flatten or otherwise deconstruct them.  This has application performance and team velocity implications.  Obviating the need for ORMs reduces both a heavy layer of indirection that produces a performance hit along with an entire series of developer tasks that must be performed in order to map data from its native format to a format imposed by the underlying data store.  The initial develop cost is obvious but the cost is transitive, carrying over to feature changes, maintenance, and new feature development.

[According to AWS][4],  
> DynamoDB is a fully managed cloud database and supports both **document and key-value store** models.

And this has a direct impact on its suitability as the LMS Portal microservice persistence technology.

## General Pros and Cons

### Pros

### Cons

### Mitigation Strategies for Shortcomings

## Custom Repository

### Approach 1: SDK Object Mapping

### Approach 2: Automapper Object Mapping

## Generic (Reusable) Repository
A generic reusable repository object can be quite useful for a number of reasons

1. It provides a standard and consistent way to perform data access across the product footprint.
2. It provides a positive impact on team velocity as it greatly reduces the level of effor required to implement data access in services.
3. For the same reasons, it increases team agility and responsiveness.
4. ...

Creating such a repository has already been accomplished using MongoDB as the underlying data store, see [MongoRepository][2].

## Appendix 1: DynamoDB Administration
### Create A Table
#### Manually
![Manual Table Creation](images/lms.s48580.dynamodb-table-list.png)

#### w/ CloudFormation

### View Table Contents
![Manual Table Creation](images/lms.s48580.dynamodb-table-item-list.png)

### View and Edit Table Item Contents
![Manual Table Creation](images/lms.s48580.dynamodb-table-item-edit.png)


[1]: https://rally1.rallydev.com/#/detail/userstory/196357987340
[2]: https://github.com/RobThree/MongoRepository
[3]: https://www.3pillarglobal.com/insights/exploring-the-different-types-of-nosql-databases
[4]: https://aws.amazon.com/dynamodb/