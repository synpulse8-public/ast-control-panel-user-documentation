# Deployment

## Using provided helm chart

### Minimal Settings for Deployment 

In your own  `Values.yaml` you have to set the `imageAst` property and potentially also `imagePullSecrets` if your registry requires authentication. 
The values that are not set in your `Values.yaml` will be taken from the default `Values.yaml` provided in the helm chart. 
Please refer to the `Values.yaml` file in the provided helm chart for more details.

For the solution to be able to start 3 environment variables need to be set:
```properties
SPRING_DATASOURCE_URL=jdbc:oracle:thin:@your_db_address:1521/YOUR_SCHEMA

SPRING_DATASOURCE_USERNAME=your_username

SPRING_DATASOURCE_PASSWORD=your_password
```
Then you need to configure AST Core, either through environment variables in the deployment (recommended, see [Configuration via YAML and environment variables](configuration_files.md#configuration-via-yaml-and-environment-variables)) or by uploading the required configuration files in the Admin UI (see [Configuration files](configuration_files.md)).
The license file always has to be uploaded in the Admin UI.

If you would need further settings like ingress, resources, port, replicas and others please refer to the `Values.yaml` file in the provided helm chart. For environment variables settings, secret settings, SSL and other please refer to the sections below.

### JWT configuration

The following properties control JWT authentication and should be reviewed before deployment.

| Property                                                                                  | Description                                       | Default                         |
|-------------------------------------------------------------------------------------------|---------------------------------------------------|---------------------------------|
| `AST_CONTROL_PANEL_SECURITY_AUTHENTICATION_JWT_BASE64_SECRET`                             | Secret used for signing and validating JWT tokens | Provided, but should be changed |
| `AST_CONTROL_PANEL_SECURITY_AUTHENTICATION_JWT_TOKEN_VALIDITY_IN_SECONDS`                 | Token expiration duration                         | 86400 (24 hours)                |
| `AST_CONTROL_PANEL_SECURITY_AUTHENTICATION_JWT_TOKEN_VALIDITY_IN_SECONDS_FOR_REMEMBER_ME` | Token expiration when "remember me" is selected   | 2592000 (30 days)               |


!!! warning "Important"
    We advise to set the property AST_CONTROL_PANEL_SECURITY_AUTHENTICATION_JWT_BASE64_SECRET with a BASE64 encoding at least 256 bits long.
    You can use the openssl library with this command to generate the string: `openssl rand -base64 64`.

The base64 secret should be stored as a Kubernetes secret (see [Using env and envSecrets](#using-env-and-envsecrets))




### Setting up environment variables
#### Using env and envSecrets
To set up environment variables for the application, you can use the `env` section in the `Values.yaml` file of the helm chart. Here is an example of how to set up the required environment variables:

```yaml
env:
  SPRING_DATASOURCE_URL: "jdbc:oracle:thin:@your_db_address:1521/YOUR_SCHEMA"
  SPRING_DATASOURCE_USERNAME: your_username
```
For environment variables that contain sensitive information, such as `SPRING_DATASOURCE_PASSWORD`, it is recommended to use Kubernetes secrets. You can create a secret and then reference it in the `Values.yaml` file. Here is an example of how to reference it:
```yaml
envSecrets:
  SPRING_DATASOURCE_PASSWORD:
    secretName: ast-control-panel-db-password-secret
    key: password
```
The AST Core configuration (global settings, properties and Avaloq instances) can be set up the same way with the `ASTCORE_*` environment variables. See [Configuration via environment variables](configuration_files.md#configuration-via-environment-variables).

#### Using the spring additional configuration file
Alternatively, you can set up environment variables by using an additional configuration file. You can create a file named `ast-control-panel.properties` and add your environment variables in the following format:
```properties
spring.datasource.url=jdbc:oracle:thin:@your_db_address:1521
```
Then, you can mount this file as a volume in your deployment and specify the path to this file in the `SPRING_CONFIG_ADDITIONAL_LOCATION` environment variable. Here is an example of how to do this in the `Values.yaml` file:
```yaml
env:
  SPRING_CONFIG_ADDITIONAL_LOCATION: "/deployment/ast-control-panel.properties"
```
You can mount the file as a secret or you can put it into the ```files``` directory of the helm chart and mount it as a config map. The config map name is ```controlpanel-config``` and the subpath is ```additional_config.properties```. For more detail see [Mounting Volumes](#mounting-volumes)

### Mounting volumes 
To mount a volume , you can use the `volumes` and `volumeMounts` sections in the `Values.yaml` file. Example of mounting a secret and a config map as volumes:
```yaml
# Volume mounts for the container. Optional.
volumeMounts:
    - name: saml-truststore
      mountPath: /deployments/data/saml-truststore
      readOnly: true
    - name: astconfig-volume
      mountPath: /home/jboss/ast.properties
      subPath: ast.properties
      readOnly: true
# Volumes for the pod. Optional.
volumes:
    - name: saml-truststore
      secret:
        secretName: samlTruststore
    - name: astconfig-volume
      configMap:
        name: astconfig
```
#### Mounting of ast.properties (Optional)
!!! warning "Deprecated"
    Mounting `ast.properties` is deprecated and will be removed in a later release. It is used only when `ast-core.configuration-source` is `file` (the default) and is ignored when it is `yaml`.
    Configure AST Core through `env` and `envSecrets` instead, see [Configuration via environment variables](configuration_files.md#configuration-via-environment-variables) and [Migrating to the YAML configuration](configuration_files.md#migrating-to-the-yaml-configuration).

If you want to mount(For more detail see [Mounting Volumes](#mounting-volumes)) the ```ast.properties``` instead of uploading them manually in the admin section of the app, you can use the provided config map. 
You need to put the file you want to mount into the ```files``` directory of the helm chart and then specify the name of the file in the `Values.yaml` file.
For mounting of the ```ast.properties``` you can use the core-config config map. For example, for ```ast.properties``` the subpath is ```ast.properties```.
!!! warning "Important"
    If you want to use this option, you need to specify the path to the properties file in the `ast-core.properties-file-path` property in the admin UI or as an environment variable. 
    Check the [Configuration](admin.md#configuration) section for more details.

### Setting up a keystore for SSL
You can do this by creating a secret with the keystore file and then mounting it as a volume in your deployment. Also you need to set up some environment variables to specify the path to the truststore and its password. 
Here is an example of how to do this in the `Values.yaml` file:
```yaml
# Environment variables for the container. Optional. Add as needed.
env:
  SERVER_SSL_ENABLED: true
  SERVER_SSL_KEY_STORE_TYPE: JKS  #depends on your preference
  SERVER_SSL_KEY_STORE: file:/deployments/data/ssl-keystore/keystore.jks
  SECURITY_REQUIRE_SSL: true

# Environment variables from Kubernetes secrets. Optional. Add as needed.
envSecrets:
  SERVER_SSL_KEY_STORE_PASSWORD:
    secretName: ssl-password-secret
    key: password

# Volume mounts for the container. Optional.
volumeMounts:
  -   name: ssl-keystore
      mountPath: /deployments/data/ssl-keystore
      readOnly: true

# Volumes for the pod. Optional.
volumes:
  -   name: ssl-keystore
      secret:
        secretName: your-ssl-keystore-secret-name
```

### Setting up a truststore for SSL
You can set up a truststore for SSL by creating a secret with the truststore file and then mounting it as a volume in your deployment(similar as [Setting up a keystore for SSL](#setting-up-a-keystore-for-ssl) ). 
Also, you need to set up some environment variables to specify the path to the truststore and its password. Here is an example of how to do this in the `Values.yaml` file:
```yaml
# Environment variables for the container. Optional. Add as needed.
env:
  JAVAX_NET_SSL_TRUSTSTORE: /deployments/data/truststore.p12

# Environment variables from Kubernetes secrets. Optional. Add as needed.
envSecrets:
  JAVAX_NET_SSL_TRUSTSTORE_PASSWORD:
    secretName: ssl-password-secret
    key: password
# Volume mounts for the container. Optional.
volumeMounts:
  -   name: ssl-truststore
      mountPath: /deployments/data/truststore.p12
      readOnly: true

# Volumes for the pod. Optional.
volumes:
  -   name: ssl-truststore
      secret:
        secretName: your-ssl-truststore-secret-name
```

Another option is to use just the cacerts.
```yaml
# Environment variables for the container. Optional. Add as needed.
env:
  JAVAX_NET_SSL_TRUSTSTORE: /deployments/data/cacerts
# Volume mounts for the container. Optional.
volumeMounts:
  -   name: cacerts
      mountPath: /deployments/data/cacerts
      readOnly: true

# Volumes for the pod. Optional.
volumes:
  -   name: cacerts
      secret:
        secretName: cacerts-secret-name
```

### Setting a custom context path
By default, the application is served at the root context path. If you want to serve the application at a custom context path, you can set the `context-path` property in the Values.yaml file. 
!!! warning "Important"
    The context path setting requires a cookie to work properly. If you set a custom context path, make sure to configure your ingress or load balancer to handle cookies correctly. 
    Otherwise, you may encounter issues with the application. The cookie looks like this: contextPath=/your-context-path

### Other settings
For other possible settings like ingress, resources, port, replicas and others please refer to the `Values.yaml` file in the provided helm chart.

## Using docker
You can run the application in the command line using docker. The app should be deployed like this only for test purposes. For minimal settings you need to set up the same environment variables as for the helm chart deployment. Here is an example of how to run the application using docker with the required environment variables:
```bash
docker run -e SPRING_DATASOURCE_USERNAME=your_username -e SPRING_DATASOURCE_URL=jdbc:oracle:thin:@your_db_address:1521/YOUR_SCHEMA -e SPRING_DATASOURCE_PASSWORD=your_password --network host path/to/your/image/ast-control-panel:image_tag
```
You can pass the AST Core configuration as `ASTCORE_*` environment variables with `-e` (see [Configuration via environment variables](configuration_files.md#configuration-via-environment-variables)), or upload the required configuration files after the application is started (see [Configuration files](configuration_files.md)).

As in the helm chart deployment, you can also set up environment variables using an additional configuration file and mount it as a volume in the docker container. 
You can use the same example of the `ast-control-panel.properties` file and specify the path to this file in the `SPRING_CONFIG_ADDITIONAL_LOCATION` environment variable.

## Using your own deployment setup
You can also deploy the application on your own without using the provided helm chart.
In this case we can provide limited support as we have no knowledge about your infrastructure and deployment setup.

## Management endpoints
The application exposes its management endpoints under the `/management` path instead of the standard Spring Boot `/actuator` path. 
The standard endpoints such as `/actuator/health` or `/actuator/info` are not available.

| Endpoint             | Purpose                                                                                                                              |
|----------------------|--------------------------------------------------------------------------------------------------------------------------------------|
| `/management/health` | Health status of the application. Use it for Kubernetes liveness/readiness probes, load balancer health checks and monitoring tools. |
| `/management/info`   | Application information such as the deployed version (`git.build.version`), commit ID, active Spring profiles and the AST Core configuration source (`astCore.configurationSource`). |
| `/management/prometheus` | Application metrics in the Prometheus format. Protected by a dedicated scrape credential, see [Prometheus metrics](#prometheus-metrics). |

`/management/health` and `/management/info` are accessible without authentication.

!!! info
    If you set a [custom context path](#setting-a-custom-context-path), the endpoints are served under it, e.g. `/your-context-path/management/health`.

### Prometheus metrics
The application can export its metrics (JVM, HTTP requests, database connection pool and others) to Prometheus at `/management/prometheus`. 
All metrics carry the `application` tag with the application name.

The endpoint only accepts a dedicated scrape credential sent with HTTP Basic authentication, regardless of the login mode. User and admin logins, local or SSO, are not accepted. 
As long as no scrape credential is configured, the endpoint stays closed and returns `401 Unauthorized`.

| Property                                    | Environment variable                      | Description                         |
|---------------------------------------------|-------------------------------------------|-------------------------------------|
| `ast-control-panel.metrics.scrape.username` | `ASTCONTROLPANEL_METRICS_SCRAPE_USERNAME` | User name Prometheus scrapes with.  |
| `ast-control-panel.metrics.scrape.password` | `ASTCONTROLPANEL_METRICS_SCRAPE_PASSWORD` | Password Prometheus scrapes with.   |

!!! warning "Important"
    Both the user name and the password have to be set. If only one of them is set, the endpoint stays closed and a warning is logged on startup.

You can check the endpoint with:
```bash
curl -u prometheus:<password> http://<host>:<port>/management/prometheus
```

#### Enabling metrics in the helm chart
Metrics are disabled in the helm chart by default. To enable them:

1. Create a Kubernetes secret with the scrape credential in the namespace of the deployment:
    ```bash
    kubectl create secret generic ast-metrics-scrape --from-literal=username=prometheus --from-literal=password=<password>
    ```
2. Set `metrics.enabled: true` in your `Values.yaml`. The chart then passes the credential from the secret to the application, so you don't have to add the environment variables to `env` or `envSecrets`.
3. Choose how Prometheus finds the application: with a `ServiceMonitor` (Prometheus Operator) or with pod annotations.

```yaml
metrics:
    enabled: true
    scrapeSecret:
        name: ast-metrics-scrape
        usernameKey: username
        passwordKey: password
    podAnnotations:
        enabled: false
    serviceMonitor:
        enabled: true
        interval: 30s
        labels:
            release: kube-prometheus-stack
        scheme: http
        tlsConfig: {}
```

| Value                            | Description                                                                                                       | Default              |
|----------------------------------|-------------------------------------------------------------------------------------------------------------------|----------------------|
| `metrics.enabled`                | Passes the scrape credential to the application. Required for the options below.                                 | `false`              |
| `metrics.scrapeSecret.*`         | Name of the secret and the keys of the user name and password in it.                                             | `ast-metrics-scrape`, `username`, `password` |
| `metrics.serviceMonitor.enabled` | Creates a `ServiceMonitor` that scrapes the endpoint with the credential from the secret.                        | `false`              |
| `metrics.serviceMonitor.interval`| Scrape interval.                                                                                                  | `30s`                |
| `metrics.serviceMonitor.labels`  | Labels of the `ServiceMonitor`. They have to match the `serviceMonitorSelector` of your Prometheus.              | `{}`                 |
| `metrics.serviceMonitor.scheme`  | `http`, or `https` if [SSL is enabled in the container](#setting-up-a-keystore-for-ssl).                          | `http`               |
| `metrics.serviceMonitor.tlsConfig` | TLS settings of the scrape, e.g. `insecureSkipVerify: true` for a self-signed certificate.                     | `{}`                 |
| `metrics.podAnnotations.enabled` | Adds the `prometheus.io/scrape`, `prometheus.io/port` and `prometheus.io/path` annotations to the pod.           | `false`              |

The chart adds the [custom context path](#setting-a-custom-context-path) to the scrape path automatically.

!!! info "ServiceMonitor"
    The `ServiceMonitor` requires the Prometheus Operator (e.g. the `kube-prometheus-stack`) and its CRDs in the cluster. 
    The scrape secret has to be in the same namespace as the deployment.

!!! warning "Pod annotations"
    The annotations cannot carry the credential. The Prometheus scrape job that discovers the pods has to be configured with `basic_auth` using the scrape credential, otherwise the scrape fails with `401 Unauthorized`.

#### Without the helm chart
In a [docker](#using-docker) or [your own](#using-your-own-deployment-setup) deployment, set the `ASTCONTROLPANEL_METRICS_SCRAPE_USERNAME` and `ASTCONTROLPANEL_METRICS_SCRAPE_PASSWORD` environment variables and configure your Prometheus scrape job with `basic_auth` and the path `/management/prometheus`.

#### HTTP request percentiles
HTTP request durations (`http_server_requests_seconds`) are exported as histogram buckets, so you can calculate percentiles in Prometheus, for example the 95th percentile per URI:
```promql
histogram_quantile(0.95, sum by (le, uri) (rate(http_server_requests_seconds_bucket[5m])))
```

