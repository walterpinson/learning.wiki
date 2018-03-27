# Using Postman to Test Secure APIs

## Overview
The LMS Portal adheres to a microservices architecture in which services are exposed to client applications via REST APIs. These APIs are secured using the industry standard OAuth 2.0 protocol.

In order to manually test the secured APIs, a valid OAuth access token must be presented with each API call as Bearer token within an Authorization header.

```curl
curl GET https://api.shared-dev.pf-labs.net/lms/anyapi \
    -H "Authorization: Bearer mytoken123"
    -H "Accept: application/json"
```

This docucment details this process.

## IdentityServer4, OpenID Connection & OAuth 2.0
The LMS IdP is built on top of IdentityServer4.  The IdP strictly adheres to the OIDC and OAuth2 protocols.  A user, via an application, interacts with the IdP in order to obtain various types of tokens.  These tokens can be used to obtain information about the user or access API resources.

The user / application tells the IdP what types of tokens it is interested in based on the specified ```response_type``` in the authorization request.  It is important to keep the following [```response_type``` specifications][1] in mind.

> ```id_token``` requests an identity token (only identity scopes are allowed)

> ```token``` requests an access token (only resource scopes are allowed)

> ```id_token token``` requests an identity token and an access token

It is also important to keep mind that when an ```id_token``` is requested in the context of the Implicit Grant flow, a nonce must be provided.

## Postman
This document is a Peoplefluent LMS supplemental.  For comprehensive documentation, please read the complete tutorial on [Postman Authorization][2].

![Get New Access Token Button](images/lms.technology.postman-get-new-access-token-button.png)

Prior to calling an LMS Portal API inside Postman, the user should click the **Get New Access Token** button.  The user is then presented with the following screen.

![Get New Access Token](images/lms.technology.postman-request-token.png)

The following table provides guidance on how to copmlete the new access token request form.

| Field Name | Information
| :--- | :---
| Token Name | This can be whatever you want it to be.  Label used to identify tokens meant for a particular use.
| Grant Type | Implicit
| Callback URL | This must be the Postman callback.  https://www.getpostman.com/oauth2/callback
| Auth URL | See **Authorization Request Parameters**, below.
| Client ID | postman-test. This is a client configured within the IdP for the sole purpose of supporting Postman.
| Client Secret | empty guid
| Scope | See **Scopes**, below.
| State | Leave it empty
| Client Authentication | Must be Send as Basic Auth header


### Scopes
Scopes will determine which APIs the user can and cannot call.  Each API defines its own scopes and there are mechanisms for associating users with scopes that are beyond the *scope* of this document.

The important thing is that the user include all scopes necessary to perform the desired operations in the access token request scope field.

Other scopes, such as `openid`, `profile`, and `email` are directly related to `id_token` and obtaining user information.

### Authorization Request Parameters
#### Overview
A user requests authentication and authorization by calling the IdP authorization endpoint.  In the case of the LMS IdP (IdentityServer4) this is `https://{baseUrl}/connect/authorize`.

The Postman, Get New Access Token dialog box does not contain input fields for all of the settings that need to be sent to the LMS IdP.  To get around this shortcoming, additional values have to be set directly on the Auth URL query string.

#### acr_values
##### tenant
The LMS Portal is a multitenant application.  And the IdP needs to know against which tenant the user must be authenticated. This is achieved by placing an acr_values parameter on the authorization URL query string: ```acr_values=tenant:contoso```.

##### idp
The LMS Portal supports stand-alone mode, where it leverages native authentication.  But it also support integrated mode, where the application is integrated with the Productivity Platform.  In the case of the latter, the user must indicate that authentication is to occur against the iPaaS IdP.  This is achieved by placing an acr_values parameter on the authorization URL query string: ```acr_values=idp:ipaas```.

#### response_type
The ```response_type``` parameter is how the user conveys to the IdP which types of tokens are being requested (and which OAuth2 authorization flow is being initiated).

In the context of the Implicit Grant flow, the user can request any combination of ```token``` and ```id_token```.

- ```token```
- ```id_token```
- ```token id_token```

#### nonce
When an id_token is requested in the Implicit Grant flow context, the LMS IdP requires a nonce.  In cryptography, a nonce is an arbitrary number that can only be used once.  LMS Portal client applications should send and track nonces in order to defend against replay attacks.

## Appendix 
### Resources

| Name | Description 
| :--- | :---
| [Authorize Endpoint][1] | IdentityServer4 documentation for its support for OIDC and OAuth2 authorization request parameters
| [Postman Authorization][2] | Documentation for Sending Api Requests with Authorization via Postman.

[1]: http://docs.identityserver.io/en/release/endpoints/authorize.html
[2]: https://www.getpostman.com/docs/v6/postman/sending_api_requests/authorization