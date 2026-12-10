# Release notes

## Version 5.5.0

#### New Features

- Local authentication and OIDC SSO (e.g. Keycloak) can be enabled together with `AST_CONTROL_PANEL_AUTH_PROVIDERS` (`local`, `oidc-rs` or `local,oidc-rs`). A user can sign in both ways, and User management shows each user's authorization methods. [Read more](keycloak.md)
- Passwords can be set or changed only for users with a local password, and only in a session signed in locally. [Read more](login.md#account-settings)
- Roles of SSO users come from the identity provider's token and cannot be edited in User management. [Read more](admin.md#user-management)
- The AST Core configuration (`ast.globalsettings`, `ast.properties`, Avaloq instances) can be defined in the deployment via YAML or `ASTCORE_*` environment variables by setting `ast-core.configuration-source: yaml`. [Read more](configuration_files.md#configuration-via-yaml-and-environment-variables)
- Avaloq instances can be configured with `ast-core.avaloq-instances`, so passwords can be kept in Kubernetes secrets. Instances and single settings can also override the uploaded files. [Read more](configuration_files.md#avaloq-instances)
- **View effective** in Admin > Configuration shows the `ast.properties` and `ast.globalsettings` used for script runs, with secrets masked. [Read more](admin.md#configuration)
- The deployment configuration is validated on startup; the application does not start if it is invalid. The active source is logged and returned by `/management/info`. [Read more](configuration_files.md#validation)
- The helm chart `Values.yaml` includes `ASTCORE_*` examples, and empty or quoted `env` values are now rendered correctly. [Read more](deployment.md#using-env-and-envsecrets)
- Multiple test sets can be selected (`Ctrl`/`Shift` + click) and run with **Execute now**, each as its own execution. [Read more](test_sets.md#executing-several-test-sets-at-once)
- Multiple selected test sets can be deleted at once; either all or none are deleted, and their executions are kept. [Read more](test_sets.md#deleting-several-test-sets)
- A running trial run can be stopped with the stop icon in its window; the log so far is kept and the run is shown as **Cancelled**. [Read more](test_case_repository.md#stopping-a-trial-run)
- Application metrics can be exported to Prometheus at `/management/prometheus`, protected by a dedicated scrape credential. The helm chart can create a `ServiceMonitor` or add scrape pod annotations; both are off by default. [Read more](deployment.md#prometheus-metrics)

#### Changes

- The AI assistant moved to the new **AI Assistant** tab in the right panel of an open test case, with quick actions and a per-test-case history. **Apply** replaces the editor content without saving. [Read more](ai.md#ai-assistant)
- Execution results use the same status icons everywhere, including the new **Execution Status** column and the *Last 10 runs* strip. [Read more](test_case_repository.md#run-history)
- Duplicated test sets are named *&lt;original name&gt; [Copy]* so they are listed next to the original. [Read more](test_sets.md#duplicate-test-set)
- With `ast-core.configuration-source: yaml`, uploading `ast.properties`/`ast.globalsettings` and editing the *Core properties file path* in the Admin UI is disabled. [Read more](admin.md#configuration)

#### Deprecated

- The `keycloak` Spring profile; use `AST_CONTROL_PANEL_AUTH_PROVIDERS=oidc-rs` instead. It still works when the setting is not set and logs a warning. [Read more](keycloak.md#migrating-from-the-keycloak-profile)
- The file-based AST Core configuration (uploading files in the Admin UI, `ast-core.properties-file-path`, helm value `astPropertiesFileName`). It remains the default and logs a warning on startup. [Read more](configuration_files.md#migrating-to-the-yaml-configuration)

#### Removed

- The JHipster framework was removed. Its `jhipster.*` properties are now `ast-control-panel.*`, so rename environment variables such as `JHIPSTER_SECURITY_AUTHENTICATION_JWT_BASE64_SECRET` to `AST_CONTROL_PANEL_SECURITY_AUTHENTICATION_JWT_BASE64_SECRET`. The old names are no longer read. [Read more](deployment.md#jwt-configuration)
- `GET /api/execution/SGKB/Jira/XRay/{processExecutorId}`; use `GET /api/execution/xray/{processExecutorId}` instead.

#### Bug Fixes

- The AST script execution configuration files (`ast.properties`, `ast.globalsettings`, license) and the settings of Admin > Configuration could be read and changed through the API by any logged-in user. These endpoints now require the admin role and return `403 Forbidden` to other users. [Read more](admin.md#configuration)

#### Other

- Frontend and Backend dependency updates
- Upgraded to Spring Boot 4.2.x