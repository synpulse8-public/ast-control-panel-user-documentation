# Frequently asked questions
#### After setting a custom context path, the application is not working properly, how to fix it?
Make sure that your ingress or load balancer is configured to handle cookies correctly. 
The context path requires a cookie to work properly, so if the cookies are not handled correctly, the application may not work as expected.
For more information on how to set a custom context path, see the [Setting a custom context path](deployment.md#setting-a-custom-context-path) section in the [Deployment](deployment.md) documentation.

---

#### Scheduled executions are not running, how to fix it?
Restart the pod where the application is running. This will trigger the scheduler to start working again and the scheduled executions should run as expected.

---

#### Can the Avaloq database connection credentials be stored as a secret?
Yes. Define the Avaloq instances in the deployment with the `ASTCORE_AVALOQINSTANCES_<i>_*` environment variables and take the password from a Kubernetes secret via `envSecrets`, e.g. `ASTCORE_AVALOQINSTANCES_0_PASSWORD`.
This works with both configuration sources, so you can also keep the uploaded ast.properties file and only move the Avaloq connections to the deployment.
For more information see [Configuration via environment variables](configuration_files.md#configuration-via-environment-variables) in the [Configuration files](configuration_files.md) documentation.

---

#### Can the applications database credentials be stored as a secret?
Yes, if you decide to use environment variables for setting up the database connection, you can store the password in a secret and reference it in the `Values.yaml` file. For more information see [Setting up environment variables](deployment.md#setting-up-environment-variables) section in the [Deployment](deployment.md) documentation.
If you decide to use a custom configuration file ([Additional config file](deployment.md#using-the-spring-additional-configuration-file)) for these variables, then you need to store the whole file as a secret if you want to use secrets for storing the database connection details. For more information refer to the [Deployment](deployment.md) documentation.

---

#### I have set up my Jira Xray / ALM integration, but the solution is throwing a certificate/ssl error. How to resolve this issue?
Most probably your Xray/ALM instance is using a self-signed certificate, so you need to import the certificate in the Java keystore/truststore of the application.
You can do this via setting correct environment variables in your deployment file. For more information on how to do this, see the [Setting up a truststore for SSL](deployment.md#setting-up-a-truststore-for-ssl) or [Setting up a keystore for SSL](deployment.md#setting-up-a-keystore-for-ssl).

---

#### After SSO activation, I am getting 401 Unauthorized error when trying to access the API, how to fix it?
When only the `oidc-rs` provider is enabled, the authentication endpoint is disabled and each request to the API will require a Bearer token from your identity provider. If you also need local accounts, enable both providers with `AST_CONTROL_PANEL_AUTH_PROVIDERS=local,oidc-rs`. Also check that the `iss` claim of the token matches `SPRING_SECURITY_OAUTH2_RESOURCESERVER_JWT_ISSUER_URI`. For more information, see [Authentication and SSO (OIDC)](keycloak.md).

---

#### Signing in through SSO fails with 403 Forbidden, how to fix it?
Check the `message` in the response:

- *A local account already uses this username*: a local AST user has the same username as the SSO user. Set that local user's email to the user's verified email at the identity provider in [User management](admin.md#user-management); the next SSO sign-in links both accounts. Make sure the identity provider sends the `email_verified` claim.
- *User account is disabled*: the user is deactivated in the AST Control Panel. Activate the user in [User management](admin.md#user-management).

See [How SSO users are matched to AST users](keycloak.md#how-sso-users-are-matched-to-ast-users).

---

#### The application experienced a crash and the test run logs are not accessible, how to retrieve the logs?
Unfortunately, in this case, the logs are not retrievable as they were not saved in the database. 
The logs are stored in the database only after the test run is finished, so if the application crashes during the test run, the logs will not be saved and therefore not accessible.

---

#### The health check on `/actuator/health` is not responding, where is the health endpoint?
The application does not use the standard Spring Boot `/actuator` path. The health status is available at `/management/health` and does not require authentication.
Use this path when configuring Kubernetes liveness/readiness probes, load balancer health checks or monitoring tools.
For more information see the [Management endpoints](deployment.md#management-endpoints) section in the [Deployment](deployment.md) documentation.

---

#### How can I check which version of the application is deployed?
The version is displayed on the [landing page](navigation.md#landing-page) after logging in.
Alternatively, open the `/management/info` endpoint, which does not require authentication. The deployed version is shown in the `git.build.version` field, together with the commit ID and the active Spring profiles.
For more information see the [Management endpoints](deployment.md#management-endpoints) section in the [Deployment](deployment.md) documentation.
