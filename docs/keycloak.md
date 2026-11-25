# Authentication and SSO (OIDC)

The AST Control Panel supports two authentication providers:

| Provider  | Description                                                                                                       |
|-----------|-------------------------------------------------------------------------------------------------------------------|
| `local`   | Local accounts managed in the AST Control Panel. Users sign in with username and password on the login page.     |
| `oidc-rs` | Single sign-on (SSO) through an OpenID Connect (OIDC) identity provider. The AST Control Panel acts as an OAuth2 resource server and authenticates users with a Bearer token (JWT) issued by the identity provider. |

The `oidc-rs` provider works with OIDC identity providers that issue signed JWT access tokens, for example Keycloak, Microsoft Entra ID or Okta. The examples on this page use Keycloak.

You can enable one of the providers or both of them at the same time. When both are enabled, users with a local account can still sign in on the login page while other users sign in through SSO, and one AST user can use both sign-in methods.

### Choosing the authentication providers

The enabled providers are set with the `AST_CONTROL_PANEL_AUTH_PROVIDERS` environment variable. If the variable is not set, only `local` is enabled.

| Value           | Behavior                                                                                                                            |
|-----------------|-------------------------------------------------------------------------------------------------------------------------------------|
| `local`         | Default. Only local accounts can sign in.                                                                                           |
| `oidc-rs`       | Only SSO. The login page and the `/api/authenticate` endpoint are disabled and every API request requires a Bearer token from the identity provider. |
| `local,oidc-rs` | Both. Requests with a Bearer token issued by the configured identity provider are authenticated through SSO, all other requests use local authentication. |

Example:
```properties
AST_CONTROL_PANEL_AUTH_PROVIDERS=local,oidc-rs
```

!!! info
    The application logs the enabled providers on startup, for example `Auth providers enabled: [local, oidc-rs]`. An unknown or empty value stops the application from starting.

The list of enabled providers is publicly available at `GET /api/auth/providers`. The login page uses it to decide whether to show the sign-in form.

### SSO setup

#### Prerequisites

- The app does not redirect to the login page of the identity provider; the authentication process is handled outside of the application. This means that you need to have a service which adds the authorization header with a valid Bearer token to each request when accessing the AST Control Panel. You can ask the administrator of your identity provider for more details, as we have no knowledge about your setup.

#### Identity provider requirements

The Bearer token must be a signed JWT that contains:

| Claim                                   | Purpose                                                                                       |
|-----------------------------------------|-----------------------------------------------------------------------------------------------|
| `iss`                                   | Required. Must match `SPRING_SECURITY_OAUTH2_RESOURCESERVER_JWT_ISSUER_URI`.                  |
| `sub`                                   | Required. Stable ID of the user at the identity provider. Used to recognize the user on later sign-ins. |
| Username claim                          | Required. Configured with `AST_CONTROL_PANEL_SSO_USERNAME_CLAIM`, e.g. `preferred_username`.   |
| Roles claim                             | Required for access. Configured with `AST_CONTROL_PANEL_SSO_ROLES_CLAIM`. Must contain a list of role or group names. |
| `email`, `email_verified`               | Optional. Needed to link SSO users to existing AST users by email. The email is used only if `email_verified` is `true`. |
| `given_name`, `family_name`             | Optional. First and last name of users created through SSO.                                   |

!!! info
    Not every identity provider sends `email_verified` by default. Without it, SSO users are not linked to existing AST users by email; see [How SSO users are matched to AST users](#how-sso-users-are-matched-to-ast-users).

#### Setup
!!! info
    All of these environment variables need to be set up in the same place as the variables mentioned in the [Minimal deployment settings](deployment.md#minimal-settings-for-deployment)

1. Enable the `oidc-rs` provider, either alone or together with `local`:
    ```properties
    SPRING_PROFILES_ACTIVE=prod,api-docs
    AST_CONTROL_PANEL_AUTH_PROVIDERS=oidc-rs
    ```
!!! warning "Important"
    prod and api-docs profiles have to be specified also when using SSO; otherwise, the app would start in dev profile, which could corrupt the data in your db.

2. To set up OAuth2 correctly these two variables need to be set with the issuer and the JWK set URL of your identity provider. They are required when `oidc-rs` is enabled. Example for Keycloak:
    ```properties
    SPRING_SECURITY_OAUTH2_RESOURCESERVER_JWT_ISSUER_URI=https://your.keycloak.address.com/realms/your_realm_name

    SPRING_SECURITY_OAUTH2_RESOURCESERVER_JWT_JWK_SET_URI=https://your.keycloak.address.com/realms/your_realm_name/protocol/openid-connect/certs
    ```
!!! info
    For the `SPRING_SECURITY_OAUTH2_RESOURCESERVER_JWT_JWK_SET_URI`, use the JWK URL provided by your identity provider. You find it as `jwks_uri` in the OpenID configuration of the provider (`<issuer>/.well-known/openid-configuration`). For Keycloak it is usually the URL with /certs at the end.

    When both providers are enabled, the `iss` claim of the Bearer token is compared with `SPRING_SECURITY_OAUTH2_RESOURCESERVER_JWT_ISSUER_URI` (a trailing slash is ignored) to decide whether a request is authenticated through SSO.

3. Other settings that have to be configured in the deployment file:


| Configuration key                                   | Description                                                                 |
|-----------------------------------------------------|-----------------------------------------------------------------------------|
| `AST_CONTROL_PANEL_SSO_USERNAME_CLAIM`              | Specifies the claim from which the username will be extracted. The username must be unique. |
| `AST_CONTROL_PANEL_SSO_ROLES_CLAIM`                 | Specifies the claim from which the roles will be extracted.                 |
| `AST_CONTROL_PANEL_SSO_ROLE_MAPPING_ROLE_ADMIN`     | Specifies which roles from the claims will be mapped to the **admin** role in the application. Multiple roles can be configured. |
| `AST_CONTROL_PANEL_SSO_ROLE_MAPPING_ROLE_USER`      | Specifies which roles from the claims will be mapped to the **user** role in the application. Multiple roles can be configured. |
| `AST_CONTROL_PANEL_AUTH_OIDC_RS_ALIAS`              | Optional. Name under which SSO sign-ins are stored for each user and shown in User management. Lowercase letters, digits and `-`, at most 50 characters; `local` and `system` are not allowed. Default: `keycloak`. |

Example:
```properties
AST_CONTROL_PANEL_SSO_USERNAME_CLAIM=preferred_username

AST_CONTROL_PANEL_SSO_ROLES_CLAIM=sourceGroups

AST_CONTROL_PANEL_SSO_ROLE_MAPPING_ROLE_ADMIN=admin,admin2

AST_CONTROL_PANEL_SSO_ROLE_MAPPING_ROLE_USER=user,user2
```

!!! warning "Important"
    Set the alias before users sign in through SSO for the first time and do not change it afterwards. SSO sign-ins are stored under the alias, so after a change the users would be matched again as if they signed in for the first time. Deployments migrated from the `keycloak` profile must keep the default alias `keycloak`.

4. If your identity provider is using self-signed certificates, you need to import the certificate in the Java truststore of the application.
See the [Setting up a truststore](deployment.md#setting-up-a-truststore-for-ssl) section.

#### Migrating from the `keycloak` profile

The `keycloak` Spring profile is deprecated. It still works: if it is active and `AST_CONTROL_PANEL_AUTH_PROVIDERS` is not set, the application behaves as if `AST_CONTROL_PANEL_AUTH_PROVIDERS=oidc-rs` was set, and logs a deprecation warning on startup. If `AST_CONTROL_PANEL_AUTH_PROVIDERS` is set, the profile has no effect.

To migrate, remove `keycloak` from `SPRING_PROFILES_ACTIVE` and set the provider explicitly:
```properties
# Before
SPRING_PROFILES_ACTIVE=prod,api-docs,keycloak

# After
SPRING_PROFILES_ACTIVE=prod,api-docs
AST_CONTROL_PANEL_AUTH_PROVIDERS=oidc-rs
```

Users who already signed in through Keycloak before the upgrade are prepared for the new setup by a database migration. Their accounts are linked on their next sign-in, and a local password they had is kept. This only works with the default alias `keycloak`.

### Behavior of the application with SSO enabled

- You can navigate directly to the application and you will be logged in right away if your request carries a valid Bearer token.

- With `oidc-rs` only, the login page and the authentication endpoint are disabled and each request to the API requires a Bearer token. The API functionality remains the same but you must provide a Bearer token in the Authorization header. You can get the Bearer token from your identity provider (You need to ask its administrator for more details as we have no knowledge about your setup).

- With `local,oidc-rs`, the login page stays available for local accounts, and the API accepts both the local token from `/api/authenticate` and a Bearer token from the identity provider.

- User management stays available to administrators. Users who signed in through SSO are listed together with local users, and the *Authorization Methods* column shows how each user can sign in. See [User management](admin.md#user-management).

- Roles of users who signed in through SSO are taken from the token on every request, according to the role mapping above. Their roles and email cannot be changed in the AST Control Panel.

- A user who is deactivated in the AST Control Panel cannot sign in through SSO. The request is rejected with `403 Forbidden` and the message *User account is disabled.*

#### How SSO users are matched to AST users

When a user signs in through SSO, the AST Control Panel looks for the AST user in this order:

1. A user that is already linked to the same SSO user (by the `sub` claim of the token).
2. A user whose email equals the email in the token. This is used only if the token contains `email_verified` set to `true` and does not belong to a service account. The SSO sign-in is then linked to this user, who keeps any local password.
3. A user who signed in through Keycloak before the upgrade from the `keycloak` profile and whose username equals the username claim.
4. Otherwise, a new AST user is created from the token: the username from `AST_CONTROL_PANEL_SSO_USERNAME_CLAIM`, first and last name from the `given_name` and `family_name` claims, and the email if no other user uses it yet. Users created this way have no local password.

If no user is found in steps 1 to 3 and the username is already used by a local account, the sign-in is rejected with `403 Forbidden` and the message *A local account already uses this username. Set that user's email to the verified Keycloak email and sign in again.* (the message mentions Keycloak for every identity provider). An administrator can then set the email of the local account in [User management](admin.md#user-management) to the user's verified email at the identity provider, and the next sign-in links both.

!!! tip
    To give an existing local user SSO access, make sure their email in the AST Control Panel equals their verified email at the identity provider before their first SSO sign-in.

#### Service accounts (Keycloak)

Tokens of Keycloak service accounts are recognized by a username starting with `service-account-`. These users are created with the `client_id` claim as username and are marked as system internal users. This detection is specific to Keycloak; tokens for technical clients from other identity providers are treated like normal users.

### Behavior of the application with SSO disabled after it was enabled

If you remove `oidc-rs` from the providers after it was enabled, only local sign-in is possible. Users are no longer converted or deleted when you switch providers.

- Users with a local password, including users linked to both SSO and a local account, can sign in with their local credentials.
- Users created through SSO have no local password and cannot sign in. The *New password* field is not offered for them in User management.
- SSO links are kept, so these users are recognized again if you enable `oidc-rs` later.
