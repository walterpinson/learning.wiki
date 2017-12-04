
# LMS Onion Architecture
## Layers and Responsibilities


![LMS Onion Architecture](images/lms.onion.layers.001.png)

## Overview
## API
The API is contained in the infrastructure layer of the logical onion architecture. The API is contained in the physical Infrastructure.Api project in the Visual Studio solution. Infrastructure.API is technology-specific and implements ASP.NET WebAPI REST interfaces. Infrastructure.API is a client application that consumes the Infrastructure.Server DLL.

The API has the following responsibilities:

1. Define REST endpoints that make available the application services defined in Core.Application.Services.
1. Define a message infrastructure to pass data back and forth between the API server and it’s clients/callers.
1. Transform API message data to and from DTOs, defined in Core.Application.Messages.
1. Route incoming requests to the appropriate application services, defined in Core.Application.Services

The API will NOT contain any business logic. The API will NOT perform any direct data access.

## Other
Architecturally speaking,there can be other clients / consumers of  Infrastructure.Server. Potential other clients include Windows Services, Web Applications, WCF Servers, etc.

## Application Server
The Application Server is contained in the infrastructure layer of the logical onion architecture. The Application Server is contained in the physical Infrastructure.Server project in the Visual Studio solution. Infrastructure.Server is a consumer/client of Core.dll and other infrastructure DLLs that implement domain service interfaces. 

The Application Server has the following responsibilities:

1. Implement the application services, defined in Core.Application.Services.
1. Transform DTOs, defined in Core.Application.Messages, to and from Domain Models, defined in Core.Domain.Models.
1. Implement application service interface method business logic, leveraging domain services and domain models, defined in Core.Domain.

The Application Server will NOT perform any direct data access.

## Data Services
Data Services is contained in the infrastructure layer of the logical onion architecture. Data Services is contained in the physical Infrastructure.Data.* project in the Visual Studio solution. Infrastructure.Data.* is technology-specific according to the underlying database. Infrastructure.Server is a consumer/client of Core.dll. 

The Data Services has the following responsibilities:

1. Implement the IRepository interfaces, defined in Core.Domain.Interfaces.
1. Perform any technology-specific data transformations that may be necessary.

There will be one Infrastructure.Data.* dll for each underlying database technology. Each DLL is specialized for data access to its underlying technology.

## Other
Architecturally speaking, there will be other services defined in Core.Domain.Services that leverage external infrastructure. The implementation of these services will be encapsulated in service-specific infrastructure DLLs.


## Application Services
Application Services is contained in the Application layer of the logical onion architecture. Application Services is contained in the physical Core project in the Visual Studio solution. Core is free of any infrastructure technology-specific dependencies.(POCO)

Application Services has the following responsibilities:

1. Define the interfaces that collectively comprise the application’s public interface.

Application Services interface definitions will NOT contain any infrastructure technology-specific dependencies.

## Application Messages
Application Messages is contained in the Application layer of the logical onion architecture. Application Messages is contained in the physical Core project in the Visual Studio solution. Core is free of any infrastructure technology-specific dependencies. (POCO)

Application Messages has the following responsibilities:

1. Define one DTO type for each Domain Model that is required for Application Service responses.

Application Messages type definitions do NOT include any behaviors.
Application Services interface definitions will NOT contain any infrastructure technology-specific dependencies.


## Domain Services
Domain Services is contained in the Domain layer of the logical onion architecture. Domain Services is contained in the physical Core project in the Visual Studio solution. Core is free of any infrastructure technology-specific dependencies. (POCO)

Domain Services has the following responsibilities:

1. Define interfaces to services that are consumed by domain models in order to implement their business logic.  (This includes repositories.)
1. Implement services that have no infrastructure technology-specific dependencies.

Domain Services will NOT contain any infrastructure technology-specific dependencies. Domain Services will NOT perform any data access.

## Domain
The Domain is contained in the Domain layer of the logical onion architecture. The Domain is contained in the physical Core project in the Visual Studio solution. Core is free of any infrastructure technology-specific dependencies. (POCO)

The Domain has the following responsibilities:

1. Define entities, value objects, and aggregate roots.
1. Implement the domain’s business logic as behaviors on the various domain models.

The Domain will NOT contain any infrastructure technology-specific dependencies. The Domain will NOT perform any data access.