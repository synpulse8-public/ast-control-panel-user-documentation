# Login

You can access the control panel with local accounts managed in the Control Panel itself, with SSO through an OIDC identity provider such as Keycloak, or with both, depending on the [authentication providers](keycloak.md) enabled for your deployment.

![Screenshot of the AST sign-in form with fields for Username and Password](assets/UserDocumentationM/control_panel_login.png)
<figcaption>AST Control Panel user sign-in interface.</figcaption>

The sign-in form is shown only when local authentication is enabled. If your deployment uses only SSO, you are signed in automatically when you open the application.

!!! info
    An Administrator user with username and password "admin" is provided by default, but we recommend you create another administrator as soon as possible with a stronger password and delete the first one while logged in with the actual new administrator.

### Account settings

The account menu can be accessed by clicking on the user icon in the top right corner of the screen. It shows your username, your name and how you signed in for the current session: *Local* or *SSO*.

![Account settings](assets/UserDocumentationM/account-settings.png)
<figcaption>Account settings dropdown.</figcaption>

If you have a local password, you can change your first name and last name in the account settings. Your email can only be changed by an administrator.

You can change your password only when you signed in with your local account. If you signed in through SSO, change your password and personal information at your identity provider.

You can also sign out from the account settings dropdown.
