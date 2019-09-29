## Abstract
The purpose of the project is to make small but working user management project by using [ORY Hydra library](https://github.com/ory/hydra) as OAuth 2.0 authorization and OpenID Connect server. 

Shortly, implementation contains:
  * identity provider
    * Contains all user information as stated [by OpenID Connect 5.1 Standard claims.](https://openid.net/specs/openid-connect-core-1_0.html#StandardClaims)
    * Two-factor-authentication (2FA) support with modular way
    * Handles login and consent flows
    * User registration?
  * resource provider
    * Actual application. In this case, maybe just user profile showcase
  * Following OAuth 2.0 grants (flows) should be supported at least:
    * OAuth 2.0 Authorization Code Grant (PKCE support)

  * Integration tests. (And maybe unit tests as well)

Ideally very minimal but working application will be implemented, with comprehensive tests.

## OAuth 2.0

OAuth 2.0 Authorization Code Grant should implement/take use of  [Proof Key for Code Exchange](https://oauth.net/2/pkce/) (PKCE) (RFC 7636)

## Identity provider should be implemented

A web service should be implemented which handles the login and consent flow. 

## Resource provider should be implemented

## Some technical requirements
  * Use PostgreSQL as database for Hydra
  * Try to use HTTP/2 on all providers
  * Client side implemented with React
  * Using JWT token is discouraged as stated here: (https://www.ory.sh/docs/hydra/advanced#json-web-tokens), however not forbidden