## Abstract
The purpose of the project is to make small but working user management project by using [ORY Hydra library](https://github.com/ory/hydra) as OAuth 2.0 authorization and OpenID Connect server. 

Shortly, implementation contains:
  * identity provider
    * Contains all user information as stated [by OpenID Connect 5.1 Standard claims.](https://openid.net/specs/openid-connect-core-1_0.html#StandardClaims)
    * Two-factor-authentication (2FA) support with modular way
    * Handles login and consent flows
    * User registration?
      * Fill information, enable 2FA
    * Example: https://github.com/ory/hydra-login-consent-node
  * Application (consumer/resource provider)
    * Actual application. In this case, maybe just user organization/group/profile showcase
  * Following OAuth 2.0 grants (flows) should be supported at least:
    * OAuth 2.0 Authorization Code Grant (PKCE support)

  * Integration tests. (And maybe unit tests as well)

Ideally very minimal but working application will be implemented, with comprehensive tests.

## OAuth 2.0

OAuth 2.0 Authorization Code Grant should implement/take use of  [Proof Key for Code Exchange](https://oauth.net/2/pkce/) (PKCE) (RFC 7636)

## Identity provider should be implemented

A web service should be implemented which handles the login and consent flow. User information is stored at least with [by OpenID Connect 5.1 Standard claims level.](https://openid.net/specs/openid-connect-core-1_0.html#StandardClaims)

User information modification/acquiring should be added.
User registration added.

**It is recommended to document/design** API endpoints with [OpenAPI 3.0 specification](https://github.com/OAI/OpenAPI-Specification)
  * Left out unless spare time
### 2FA

Should be designed in modular way, that there is possibility add other ways rather easily.
Only one need to be implemented, such as Google Authenticator

## Resource provider (server) should be implemented
Resource server has at least following resources:
  
~**Organizations**~
  ~* Organization can contains some information about itself~  
  ~* Founder (Organization must have one user)~  
  ~* Organization has groups~  
  ~* Organization admin has access to everything, including all subgroups and user information, unless something excluded~  
  ~* Organization has some shared data. Eg. text which is visible only to this organization~  
  
**Groups**
  * Group has admin, and can't exist without it. 
  * Group admin sees all information about group users, user's only name/nickname
  * Group has members (Users)
  * Group can contain some information. Name, purpose etc.
  * Group has some shared data. Eg. text which is visible only to this group
  
**Users**
  * User information contains information from identity provider (OpenID Connect 5.1 Standard claims.)
  * It should contain some extra user information, such as payment data for example, which is stored to resource server instead
  * User can store some data, and set it's visibility. There is private/group mode. In private mode, set visibility per user, otherwise nobody sees is. In group mode, group sees it. Group admin and organization admin always sees it.

API for creating and modifying ~organizations and~ groups should be implemented. (No need to implement on front-end)  
~API for modifying user information should be added (Should be implemented on front-end as well, with very simple GUI)~
  * GUI left out, API for modification enough with single request. For example just POST method
API for showing all the data should be added ~and implemented on GUI~  

~**It is recommended to document/design** API endpoints with [OpenAPI 3.0 specification](https://github.com/OAI/OpenAPI-Specification)~  
  * Changed: only if there is extra time

NOTE: Resource server has it's own client, which makes requests to back-end to fetch data for example about the organizations and it's users: Server is not providing/dynamically generating static HTML on requests.

## Testing

~Some organizations~, groups and users will be created with test data. Permissions against each other will be tested with integration tests. OAuth2 Authorization Code Grant flow with PKCE support will be tested

## Documentation part

* All steps which are required to start each of the applications (Resource server back-end, front-end, identity provided back-end, front-end, hydra)
* Document all API endpoints/routes **created by you**
  * Brief description of the purpose
  * Contains at least url, and possible parameters
  * Response(s) format
* At least single diagram which describes single user login process, and user information acquiring(groups, admin level) from the resource server
* Brief documentation from the database models (what is stored and how)
* Brief descriptions of the source code, in file level(=purpose of the file)
  * If there is time, brief descriptions in class/module/function level
* How to run tests, how they are done?
* Document all possible problems or issues you encountered during project


## Some technical requirements
  * There was some talk, that NodeJS was the choice of back-end programming
  * Client side apps implemented with React
  * Use PostgreSQL as database for Hydra
  * Try to use HTTP/2 on all providers
  * Using JWT token as some cases is discouraged as stated here: (https://www.ory.sh/docs/hydra/advanced#json-web-tokens), however not forbidden

## Summary
  * Two small NodeJS back-ends should developed: for identity provider and for consumer/resource server
  * Two small front-end apps with React: for identity provider as login/consent UI and for resource server to show simple resources
  * Integration tests to test whole system