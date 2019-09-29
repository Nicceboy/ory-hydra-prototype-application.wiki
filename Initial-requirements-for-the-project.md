# Initial project requirements

## Abstract
The purpose of the project is to make small but working user management project by using [ORY Hydra library](https://github.com/ory/hydra) as OAuth 2.0 authorization and OpenID Connect server. 

Shortly, implementation contains:
  * identity provider? Or is this already implemented by OpenID Connect provider?
    * Contains all user information as stated [by OpenID Connnect 5.1 Standard claims.](https://openid.net/specs/openid-connect-core-1_0.html#StandardClaims)
    * Two-factor-authentication (2FA) support with modular way
  * resource provider
    * Actual application. In this case, maybe just user profile showcase
  * OAuth 2.0 supported grants (flows) should be at least:
    * OAuth 2.0 Authorization Code Grant
    * OAuth 2.0 Password Grant (Maybe)
    * Grants should use PKCE

  * Integration tests. (And maybe unit tests as well)

Ideally very minimal but working application will be implemented, with comprehensive tests.

## OAuth 2.0

OAuth 2.0 should implement/take use of  [Proof Key for Code Exchange](https://oauth.net/2/pkce/) (PKCE) (RFC 7636)

## Identity provider should be implemented

## Resource provider should be implemented