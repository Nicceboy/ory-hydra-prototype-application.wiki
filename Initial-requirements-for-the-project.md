# Initial project requirements

## Abstract
Summarized purpose of the project is to make small but working user management project by using [ORY Hydra library](https://github.com/ory/hydra) as OAuth2 authorization and OpenID Connect server. 

Shortly, implementation contains:
  * identity provider
    * Contains all user information
    * Two-factor-authentication (2FA) support with modular way
  * resource provider
    * Actual application. In this case, maybe just 
  * OAuth 2.0 supported grants (flows) should be at least:
    * OAuth 2.0 Password Grant
    * OAuth 2.0 Authorization Code Grant


Ideally very minimal application will be implemented, but it should be tested heavily and it should work.

## OAuth 2.0

OAuth 2.0 should implement/take use of  [Proof Key for Code Exchange](https://oauth.net/2/pkce/) (PKCE) (RFC 7636)

## Identity provider should be implemented

## Resource provider should be implemented