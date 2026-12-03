# Release notes

## Version 5.5.0

#### New Features

- Local authentication and SSO through an OIDC identity provider (e.g. Keycloak) can now be enabled at the same time with the new `AST_CONTROL_PANEL_AUTH_PROVIDERS` setting (`local`, `oidc-rs` or `local,oidc-rs`). One AST user can sign in both locally and through SSO, and User management now lists SSO users with their authorization methods. [Read more](keycloak.md)
- Passwords can be set and changed only for users with a local password, and users can change their own password only in a session signed in with their local account. [Read more](login.md#account-settings)
- Roles of users linked to SSO are taken from the identity provider's token on every request and cannot be edited in User management. [Read more](admin.md#user-management)
- The AST Core configuration (`ast.globalsettings`, `ast.properties` and the Avaloq instances) can now be defined in the deployment, through a YAML file or `ASTCORE_*` environment variables, instead of uploading the files. Set `ast-core.configuration-source` to `yaml` to use it. [Read more](configuration_files.md#configuration-via-yaml-and-environment-variables)
- Avaloq instances can be configured with `ast-core.avaloq-instances`, so Avaloq passwords can be stored in Kubernetes secrets. Avaloq instances and single global settings or properties can also be overridden on top of the uploaded files. [Read more](configuration_files.md#avaloq-instances)
- The new **View effective** button in Admin > Configuration shows `ast.properties` and `ast.globalsettings` as they are written for script runs, with secrets masked. [Read more](admin.md#configuration)
- The application checks the AST Core configuration from the deployment on startup and does not start if it is invalid. The active configuration source is logged on startup and returned by `/management/info`. [Read more](configuration_files.md#validation)
- The helm chart `Values.yaml` contains examples of the `ASTCORE_*` environment variables, and empty `env` values or values containing quotes are now rendered correctly in the deployment. [Read more](deployment.md#using-env-and-envsecrets)
- Several test sets can be selected in the test set tree with `Ctrl` + click and `Shift` + click and executed at once with **Execute now** from the context menu. Each test set is started as its own execution, and a message shows which test sets could not be started. [Read more](test_sets.md#executing-several-test-sets-at-once)
- Several selected test sets can be deleted at once with **Delete** from the context menu. After a confirmation, either all selected test sets are deleted or none of them. Their executions are kept. [Read more](test_sets.md#deleting-several-test-sets)
- A trial run that is still going can be stopped with the stop icon next to the name of its window. The log collected so far is kept, and the window shows the run as **Cancelled**. [Read more](test_case_repository.md#stopping-a-trial-run)

#### Changes

- The AI assistant moved from the floating button in the editor to the new **AI Assistant** tab in the right panel of an open test case, next to the **Details** tab. The chat offers quick actions, keeps a separate history for each test case and shows errors with options to try again or change the request. **Apply** replaces the editor content without saving the test case. [Read more](ai.md#ai-assistant)
- Execution results use the same filled status icons everywhere: the **Result** column of the test set Summary tab and of the run history dialog is now an **Execution Status** column with the icons of the execution report, and the *Last 10 runs* strip of a test case shows these icons instead of colored squares. Hover over an icon to see the status. [Read more](test_case_repository.md#run-history)
- A duplicated test set is now named *&lt;original name&gt; [Copy]* instead of *Copy of &lt;original name&gt;*, so the copy is listed next to the original test set. [Read more](test_sets.md#duplicate-test-set)
- When `ast-core.configuration-source` is `yaml`, uploading `ast.properties` and `ast.globalsettings` and changing the *Core properties file path* in the Admin UI is disabled. [Read more](admin.md#configuration)

#### Deprecated

- The `keycloak` Spring profile is deprecated. Use `AST_CONTROL_PANEL_AUTH_PROVIDERS=oidc-rs` instead. The profile still works when `AST_CONTROL_PANEL_AUTH_PROVIDERS` is not set and logs a warning on startup. [Read more](keycloak.md#migrating-from-the-keycloak-profile)
- The file-based AST Core configuration is deprecated: uploading `ast.properties` and `ast.globalsettings` in the Admin UI, mounting `ast.properties` via `ast-core.properties-file-path` and the `astPropertiesFileName` value of the helm chart. It is still the default (`ast-core.configuration-source: file`) and logs a warning on startup. [Read more](configuration_files.md#migrating-to-the-yaml-configuration)

#### Removed

- The deprecated endpoint `GET /api/execution/SGKB/Jira/XRay/{processExecutorId}` was removed. Use `GET /api/execution/xray/{processExecutorId}` instead, which returns the same Xray JSON of a script run.
