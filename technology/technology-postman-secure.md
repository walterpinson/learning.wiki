# Using Postman to Test Secure APIs

## Overview
The LMS Portal adheres to a microservices architecture in which services are exposed to client applications via REST APIs. These APIs are secured using the industry standard OAuth 2.0 protocol.

In order to manually test the secured APIs, a valid OAuth authorization token must be presented with each API call.  This docucment details this process.

## IdentityServer4, OpenID Connection & OAuth 2.0
The LMS IdP is built on top of IdentityServer4.  The IdP strictly adheres to the OIDC and OAuth2 protocols.  A user, via an application, interacts with the IdP in order to obtain various types of tokens.  These tokens can be used to obtain information about the user or access API resources.

The user / application tells the IdP what types of tokens it is interested in based on the specified ```response_type``` in the authorization request.  It is important to keep the following [```response_type``` specifications][1] in mind.

> ```id_token``` requests an identity token (only identity scopes are allowed)

> ```token``` requests an access token (only resource scopes are allowed)

> ```id_token token``` requests an identity token and an access token

It is also important to keep mind that when an ```id_token``` is requested in the context of the Implicit Grant flow, a nonce must be provided.

## Postman
![Get New Access Token Button](images/lms.technology.postman-get-new-access-token-button.png)

Prior to calling an LMS Portal API inside Postman, the user should click the **Get New Access Token** button.  The user is then presented with the following screen.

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