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
[DAX][6], the Amazon DynamoDB Accelerator, is an in-memory cache for DynamoDB that can be employed to improve performance and reduce costs.  It integrates seamlessly with DynamoDB and can be turned on with a few clicks.

##### 2. Smart Table Design
By understanding, at design time, how data will be queried the most advantageous LSIs (local secondary indexes) can be configured.  Additionally, post-design-time GSI (global secondary indexes) can be configured in order to support use-case scenarios that were unknown at design time.  These indexes diminish the need to use the `scan` operation; which is very costly.

##### 3. Eventual Consistency
Guaranteed consistency costs twice as much as does eventual consistency.  Designing the application in such a way that eventual consistency is acceptable will help minimize costs.

## Custom Repository
The custom repository strategy is the approach that requires a full repository to be developed for each aggregated root.  There is little to no code re-use in this strategy.  But this strategy is the most simple and straight-forward approach.

The PoC (proof-of-concept) includes a custom repository for the aggregated root, LearningActivity.  This custom repository, ILearningActivityRepository, was implmenented using the DynamoDB SDK for .Net Core.  The SDK includes three (3) data access mechanisms.

1. Low-level API
1. Document Interface
1. Object Persistence Interface

ILearningActivityRepository uses the Object Persistence Interface.  This interface allows the domain model's aggregated roots to be persisted, directly, as documents without the burden of, first, mapping them.  This is the most natural approach to persistence from a DDD perspective.

The Onion Architecture calls from anti-corruption layers and the PoC uses Automapper to transform objects between each layer.  Additionally, the DynamoDB SDK for .Net Core maps the domain model properties to DynamoDB table attributes.

The DynamoDB SDK's Object Persistence Interface requries that our object model be decorated with attributes that help it determine how to map the properties.  Not all properties must be decorated, however, because the OPI knows how to map certain properties and types based on convention, alone.  Partition key, sort key, and index properties must all be decorated, however.  The OPI can only map scalar types.  So mapping more sophisticated types requires a little extra effort.

That two (2) approaches to object mapping are detailed below may be misleading.  In either case, mapping occurs at both the SDK and Onion anti-corruption layers.  The difference is in which layer handles the most complexity.

### Approach 1: SDK Manual Object Mapping
This approach involves implementing DynamoDB SDK Property Converters to map properties from complex .NET objects to scalar DynamoDB types.  The property converters must implement the `IPropertyConverter` interface.

### Approach 2: SDK Conventional Object Mapping
This approach involves levaraging the DynamoDB SDK convention-based mapping mechanism.  Custom property converters are not required with this approach. But the approach does have its quirks.  The DynamoDB SDK OPI does not recognize interfaces.  It is unable to map IList or any other interface.  Therefore, hard types must be used in the decorated database model.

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
Though tables are manipulated in code, CloudFormation has been used to document the table schema and perform administrative functions to create and delete tables.

```json
{
    "Resources" : {
        "LearningActivityTable" : {
            "Type" : "AWS::DynamoDB::Table",
            "Properties" : {
                "TableName" : "lms-learning-dev.LearningActivities",
                "ProvisionedThroughput" : { "ReadCapacityUnits" : 1, "WriteCapacityUnits" : 1 },
                "KeySchema" : 
                [
                    {"AttributeName" : "CustomerId", "KeyType" : "HASH"},
                    {"AttributeName" : "Id", "KeyType" : "RANGE"}
                ],
                "AttributeDefinitions" : 
                [
                    {"AttributeName" : "Id", "AttributeType" : "S"},           
                    {"AttributeName" : "CustomerId", "AttributeType" : "S"},
                    {"AttributeName" : "Code", "AttributeType" : "S"},
                    {"AttributeName" : "Name", "AttributeType" : "S"},
                    {"AttributeName" : "Description", "AttributeType" : "S"},
                    {"AttributeName" : "Language", "AttributeType" : "S"}
                ],
                "LocalSecondaryIndexes" : [{
                    "IndexName" : "LearningActivityCode",
                    "KeySchema" : [
                        {
                            "AttributeName" : "CustomerId",
                            "KeyType" : "HASH"
                        },
                        {
                            "AttributeName" : "Code",
                            "KeyType" : "RANGE"
                        }
                    ],
                    "Projection" : {
                        "NonKeyAttributes" : [],
                        "ProjectionType" : "ALL"
                    }
                },{
                    "IndexName" : "LearningActivityName",
                    "KeySchema" : [
                        {
                            "AttributeName" : "CustomerId",
                            "KeyType" : "HASH"
                        },
                        {
                            "AttributeName" : "Name",
                            "KeyType" : "RANGE"
                        }
                    ],
                    "Projection" : {
                        "NonKeyAttributes" : [],
                        "ProjectionType" : "ALL"
                    }
                },{
                    "IndexName" : "LearningActivityDescription",
                    "KeySchema" : [
                        {
                            "AttributeName" : "CustomerId",
                            "KeyType" : "HASH"
                        },
                        {
                            "AttributeName" : "Description",
                            "KeyType" : "RANGE"
                        }
                    ],
                    "Projection" : {
                        "NonKeyAttributes" : [],
                        "ProjectionType" : "ALL"
                    }
                },{
                    "IndexName" : "LearningActivityLanguage",
                    "KeySchema" : [
                        {
                            "AttributeName" : "CustomerId",
                            "KeyType" : "HASH"
                        },
                        {
                            "AttributeName" : "Language",
                            "KeyType" : "RANGE"
                        }
                    ],
                    "Projection" : {
                        "NonKeyAttributes" : [],
                        "ProjectionType" : "ALL"
                    }
                }]
            }
        }
    }
}
```

### View Table Contents
![Manual Table Creation](images/lms.s48580.dynamodb-table-item-list.png)

### View and Edit Table Item Contents
![Manual Table Creation](images/lms.s48580.dynamodb-table-item-edit.png)


[1]: https://rally1.rallydev.com/#/detail/userstory/196357987340
[2]: https://github.com/RobThree/MongoRepository
[3]: https://www.3pillarglobal.com/insights/exploring-the-different-types-of-nosql-databases
[4]: https://aws.amazon.com/dynamodb/
[5]: https://aws.amazon.com/blogs/developer/dynamodb-datamodel-enum-support/
[6]: https://aws.amazon.com/caching/aws-caching/