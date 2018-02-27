# DynamoDB Suitability Analysis

## Overview
There is a user story, [S48580][1], in Rally that calls for determining the suitability of DynamoDB to support microservices developed under a DDD (Domain Driven Design) philosophy.

DDD leverages the repository pattern to introduce its concept of the *Repository*; which is the type of service that it uses to persist *Aggregated Root* types.  An Aggregated Root, according to DDD, is an entity type that contains (and hides) other *Enities*, *Value Types*, and *Services* and is the unit of persistence.

There are [four (4) primary types of NoSQL databases][3].
1. Key-Value Store
1. Document-based store
1. Column-based store
1. Graph-based store

Document-based NoSQL databases are generally suitable for supporting DDD efforts becuase they enable the direct persistence of in-memory objects without the need to flatten or otherwise deconstruct them.  This has application performance and team velocity implications.  Obviating the need for ORMs reduces both a heavy layer of indirection that incurs a performance hit along with an entire series of developer tasks that must be performed in order to map data from its native format to a format imposed by the underlying data store.  The initial development cost is obvious but the cost is transitive, carrying over to feature changes, maintenance, and new feature development.

[According to AWS][4],  
> DynamoDB is a fully managed cloud database and supports both **document and key-value store** models.

And this has a direct impact on its suitability as the LMS Portal microservice persistence technology.

## General Pros and Cons

### Pros
1. Has document-based NoSQL capabilities
1. Is a completely managed service
1. Does not require an ORM
1. Provies native SDKs for a number of platforms
1. Very fast reads and writes
1. Deep integration story for various other AWS services

### Cons
1. Unfamiliar pricing model; charging for reads and writes
1. Requires some table/schema design
1. Requires developer awareness of underlying database constraints
1. Limited number of indexes
1. Certain indexes must be defined when a table is created

### Mitigation Strategies for Shortcomings
#### Overcome Index Limitations
It is recommended that AWS Elastic Search be used to support full text searching so that DynamoDB `scan` operations can be avoided.  The `scan` is the most expensive DynamoDB operation in terms of read units.

#### Blunt Potential Negative Pricing
There are a number of strategies that can be employed to minimize RU (read unit) and WU (write unit) related costs.

##### 1. Cacheing
DAX, the Amazon DynamoDB Accelerator, is an in-memory cache for DynamoDB that can be employed to improve performance and reduce costs.  It integrates seamlessly with DynamoDB and can be turned on with a few clicks.

##### 2. Smart Table Design
By understanding, at design time, how data will be queried the most advantageous LSIs (local secondary indexes) can be configured.  Additionally, post-design-time GSI (global secondary indexes) can be configured in order to support use-case scenarios that were unknown at design time.  These indexes diminish the need to use the `scan` operation; which is very costly.

##### 3. Eventual Consistency
Guaranteed consistency costs twice as much as does eventual consistency.  Designing the application in such a way that eventual consistency is acceptable will help minimize costs.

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
[5]: https://aws.amazon.com/blogs/developer/dynamodb-datamodel-enum-support/