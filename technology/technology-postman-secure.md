# Using Postman to Test Secure APIs

## Overview
The LMS Portal adheres to a microservices architecture in which services are exposed to client applications via REST APIs. These APIs are secured using the industry standard OAuth 2.0 protocol.

In order to manually test the secured APIs, a valid OAuth authorization token must be presented with each API call.  This docucment details this process.

## IdentityServer4, OpenID Connection & OAuth 2.0


## Postman

![Get New Access Token](images/lms.technology.postsman-request-token.png)

### Scopes

### Authorization Request Parameters
#### Overview
#### acr_values
#### response_type
#### nonce

## Appendix 
### Resources

| Name | Description 
| :--- | :---
| [Authorize Endpoint][1] | IdentityServer4 documentation for its support for OIDC and OAuth2 authorization request parameters

[1]: http://docs.identityserver.io/en/release/endpoints/authorize.html


https://github.com/PeopleFluent/lms-docs/wiki/lms.technology.postsman-request-token.png