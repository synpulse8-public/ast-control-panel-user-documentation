# Release notes

## Version 5.5.0

#### New Features

- Local authentication and SSO through an OIDC identity provider (e.g. Keycloak) can now be enabled at the same time with the new `AST_CONTROL_PANEL_AUTH_PROVIDERS` setting (`local`, `oidc-rs` or `local,oidc-rs`). One AST user can sign in both locally and through SSO, and User management now lists SSO users with their authorization methods. [Read more](keycloak.md)
- Passwords can be set and changed only for users with a local password, and users can change their own password only in a session signed in with their local account. [Read more](login.md#account-settings)
- Roles of users linked to SSO are taken from the identity provider's token on every request and cannot be edited in User management. [Read more](admin.md#user-management)

#### Deprecated

- The `keycloak` Spring profile is deprecated. Use `AST_CONTROL_PANEL_AUTH_PROVIDERS=oidc-rs` instead. The profile still works when `AST_CONTROL_PANEL_AUTH_PROVIDERS` is not set and logs a warning on startup. [Read more](keycloak.md#migrating-from-the-keycloak-profile)
