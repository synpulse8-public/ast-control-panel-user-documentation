# Configuration Files

After deploying the application, you can configure it by uploading configuration files in the [Configuration](admin.md#configuration) section. Admin role is required to upload these files.

The AST Core configuration (the global settings file `ast.globalsettings` and the properties file `ast.properties`) can also be defined in the deployment, through environment variables or a YAML file, instead of uploading the files. See [Configuration via YAML and environment variables](#configuration-via-yaml-and-environment-variables).

!!! warning "Deprecated"
    Uploading `ast.properties` and `ast.globalsettings` in the Admin UI and mounting `ast.properties` via `ast-core.properties-file-path` are deprecated and will be removed in a later release.
    See [Migrating to the YAML configuration](#migrating-to-the-yaml-configuration).

## Required configuration files

### License file
The license file is required for the tests to run. 

You can upload the license file in the [Configuration](admin.md#configuration) section. 
This is a one-time upload and the license file will be stored in the database.
To replace the file later, upload a new version via Configuration.


The file will be provided by Synpulse and it is usually named ast.license.

### Global settings file
The global settings file configures the Avaloq business user. This file is required for the tests to run.

This file can be provided by Synpulse and it is usually named ast.globalsettings. You can upload the global settings file in the [Configuration](admin.md#configuration) section. 
This is a one-time upload and the global settings file will be stored in the database.
To replace the file later, upload a new version via Configuration.

Instead of uploading the file, you can define the global settings in the deployment with `ast-core.global-settings`. See [Configuration via YAML and environment variables](#configuration-via-yaml-and-environment-variables).

Example of the content of the global settings file:
```properties
# ###########################################################
# AST Global Setting File
#  
# $Id$
# ###########################################################

# ###########################################################
# AST
# ###########################################################

ast_user1 = avaloq
ast_user2 = avaloq
ast_bu1 = AAA
ast_bu2 = AAA



# ###########################################################
# 
# ###########################################################
```

### Properties file
The properties file is mainly used for configuring the connection to the Avaloq. This file is required for the tests to run.

This file can be provided by Synpulse and it is usually named ast.properties. You can upload the properties file in the [Configuration](admin.md#configuration) section or mount it as a volume or secret in the [deployment](deployment.md#mounting-of-astproperties-optional).

When uploaded via Configuration, the file is stored in the database. To replace it later, upload a new version via Configuration.

When mounted, the application reads it from the mounted path (see [Deployment](deployment.md#mounting-of-astproperties-optional)).

Instead of uploading or mounting the file, you can define the properties and the Avaloq instances in the deployment with `ast-core.properties` and `ast-core.avaloq-instances`. See [Configuration via YAML and environment variables](#configuration-via-yaml-and-environment-variables).

Example of the Avaloq connection in properties file:
```properties
avq.conn.INSTANCE_DEV.host = 100.10.10.20
avq.conn.INSTANCE_DEV.port = 1523
avq.conn.INSTANCE_DEV.sid = sid
avq.conn.INSTANCE_DEV.user = k
avq.conn.INSTANCE_DEV.password = password

avq.conn.INSTANCE_PROD.host = 100.10.10.21
avq.conn.INSTANCE_PROD.port = 1523
avq.conn.INSTANCE_PROD.sid = sid
avq.conn.INSTANCE_PROD.user = k
avq.conn.INSTANCE_PROD.password = password
```
!!! info
    The INSTANCE_DEV and INSTANCE_PROD are names which will be shown in the application when you select the Avaloq instance to run the tests against. 
    You can change these names to whatever you want, but make sure that the names are unique and do not contain spaces.

## Configuration via YAML and environment variables

The content of `ast.globalsettings` and `ast.properties` can be defined in the deployment under the `ast-core` prefix of the application configuration, instead of uploading the files in the Admin UI.
The application builds both files from this configuration for every script run. This way the configuration is versioned with the deployment, and passwords can be stored in Kubernetes secrets.

The license file and the report templates are not affected and are still uploaded in the [Configuration](admin.md#configuration) section.

### Configuration source

The property `ast-core.configuration-source` (environment variable `ASTCORE_CONFIGURATIONSOURCE`) defines where the base of both files comes from:

| Value            | Base of `ast.globalsettings`                    | Base of `ast.properties`                                                                     |
|------------------|-------------------------------------------------|----------------------------------------------------------------------------------------------|
| `file` (default) | The file uploaded in the Admin UI               | The file at `ast-core.properties-file-path`, or the file uploaded in the Admin UI if no path is set |
| `yaml`           | `ast-core.global-settings`                      | The default properties shipped with the application, merged with `ast-core.properties`      |

The Avaloq instances (`ast-core.avaloq-instances`) and the overrides (`ast-core.global-settings-overrides`, `ast-core.property-overrides`) are applied on top of the base in both modes.
This means you can, for example, keep the uploaded files and only move the Avaloq connections and passwords to the deployment.

!!! warning "Deprecated"
    The `file` mode is deprecated and will be removed in a later release. The application logs a warning on startup while it is used.
    See [Migrating to the YAML configuration](#migrating-to-the-yaml-configuration).

In `yaml` mode, `ast-core.properties-file-path` is ignored, and the Admin UI shows `ast.properties`, `ast.globalsettings` and the *Core properties file path* as read-only. See [Configuration](admin.md#configuration).

The active configuration source is logged on startup and returned by the [`/management/info`](deployment.md#management-endpoints) endpoint as `astCore.configurationSource`.

### Settings

| Property                             | Description                                                                                                                                                                                                                                                |
|--------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `ast-core.configuration-source`      | `file` (default) or `yaml`. See [Configuration source](#configuration-source).                                                                                                                                                                             |
| `ast-core.global-settings`           | Map of the AST global settings (e.g. `ast_user1: "avaloq"`). Used as the base of `ast.globalsettings` in `yaml` mode, ignored in `file` mode.                                                                                                                |
| `ast-core.global-settings-overrides` | List of `key` / `value` pairs that override single global settings, in both modes.                                                                                                                                                                         |
| `ast-core.properties`                | Map of AST Core properties (e.g. `ast.hp_alm: "true"`). Used as the base of `ast.properties` in `yaml` mode, together with the default properties shipped with the application, ignored in `file` mode. Set only the keys you want to add or change. |
| `ast-core.avaloq-instances`          | List of Avaloq instances. The application generates `avq.conn` and the `avq.conn.<name>.*` properties from it, in both modes. See [Avaloq instances](#avaloq-instances).                                                                                    |
| `ast-core.property-overrides`        | List of `key` / `value` pairs that override any AST Core property, in both modes.                                                                                                                                                                          |
| `ast-core.properties-file-path`      | Path to a mounted `ast.properties` file. Deprecated, used only in `file` mode.                                                                                                                                                                             |

### Default values

#### Global settings

There are no default global settings. In `yaml` mode `ast.globalsettings` contains only what you configure in `ast-core.global-settings` and `ast-core.global-settings-overrides`, so configure at least the business users and business units your tests use (e.g. `ast_user1`, `ast_user2`, `ast_bu1`, `ast_bu2`).

#### AST Core properties

In `yaml` mode the application ships default properties that apply to every client, such as thread counts, timeouts, readiness checks, the report version and the logging configuration.
They do not contain any connections, credentials or Jira and HP ALM servers, so you need to configure at least the Avaloq instances and the global settings.
In `file` mode the defaults are not used; only the uploaded or mounted `ast.properties` applies.

!!! warning "Check these defaults before switching to `yaml` mode"
    The following defaults change the behavior of test runs. Compare them with your current `ast.properties` and set your own value where it differs:

    | Property                       | Default    | Effect                                                                                     |
    |--------------------------------|------------|--------------------------------------------------------------------------------------------|
    | `ast.jira`                     | `"false"`  | Jira integration of AST Core is off. Set it to `"true"` if you use it.                     |
    | `ast.hp_alm`                   | `"false"`  | HP ALM integration of AST Core is off. Set it to `"true"` and configure the server if you use it. |
    | `ast.readiness.enabled`        | `"no"`     | Readiness checks before a test run are off.                                                |
    | `ast.avaloq.version.check`     | `"error"`  | A mismatching Avaloq version fails the test run.                                           |
    | `ast.base.threads`             | `"4"`      | Number of threads AST Core uses per test run.                                              |
    | `ast.base.debug`               | `"true"`   | Debug messages are written to the log output.                                              |
    | `ast.proxy.avaloq.session.user`| `"avaloq"` | Avaloq session user, see [Security](security-info.md).                                     |

??? info "All default AST Core properties"
    These are the defaults of version 5.5.0. Use **View effective** for `ast.properties` in the [Configuration](admin.md#configuration) section to see the values in use, including your own settings.

    | Property                                          | Default value                                                                                              |
    |---------------------------------------------------|------------------------------------------------------------------------------------------------------------|
    | `ast.base.threads`                                | `4`                                                                                                        |
    | `ast.base.threads_per_testcase_dir`               | `0`                                                                                                        |
    | `ast.controlpanel`                                | `true`                                                                                                     |
    | `ast.base.verification_failure`                   | `stop`                                                                                                     |
    | `ast.base.verification_failure_scenario`          | `continue`                                                                                                 |
    | `ast.base.log_level`                              | `detail`                                                                                                   |
    | `ast.base.debug`                                  | `true`                                                                                                     |
    | `ast.base.metatypes`                              | `metatypes.xml`                                                                                            |
    | `ast.metatypes.low_memory`                        | `true`                                                                                                     |
    | `ast.report.version`                              | `2`                                                                                                        |
    | `ast.report.not_executed_filter_level`            | `testcase`                                                                                                 |
    | `ast.avaloq.version.check`                        | `error`                                                                                                    |
    | `service.message.timeout_in_sec`                  | `230`                                                                                                      |
    | `service.booking.timeout_in_sec`                  | `300`                                                                                                      |
    | `service.doc.lock_timeout_in_sec`                 | `60`                                                                                                       |
    | `service.obj.lock_timeout_in_sec`                 | `60`                                                                                                       |
    | `service.exec_cmd.timeout_in_sec`                 | `120`                                                                                                      |
    | `service.refdoc.timeout_in_sec`                   | `120`                                                                                                      |
    | `service.wait.timeout_in_sec`                     | `300`                                                                                                      |
    | `service.file.proc_timeout_in_sec`                | `300`                                                                                                      |
    | `avq.pkp.timeout_in_sec`                          | `360`                                                                                                      |
    | `avq.pkp.default_wait`                            | `0`                                                                                                        |
    | `ast.proxy.avaloq.session.user`                   | `avaloq`                                                                                                   |
    | `ast.readiness.enabled`                           | `no`                                                                                                       |
    | `ast.readiness.check.session_level`               | `error`                                                                                                    |
    | `ast.readiness.check.sysdate_bankdate`            | `error`                                                                                                    |
    | `ast.readiness.check.ava_invalids`                | `warn`                                                                                                     |
    | `ast.readiness.check.ora_invalids`                | `warn`                                                                                                     |
    | `ast.readiness.check.test_instance`               | `off`                                                                                                      |
    | `ast.readiness.check.serpil.pos`                  | `warn`                                                                                                     |
    | `ast.readiness.check.serpil.collat_prop2`         | `warn`                                                                                                     |
    | `ast.readiness.check.serpil.collat_val2`          | `warn`                                                                                                     |
    | `ast.readiness.check.bgp`                         | `error`                                                                                                    |
    | `ast.coverage`                                    | `false`                                                                                                    |
    | `coverage.bt.name`                                | `misc`                                                                                                     |
    | `coverage.bt.stat.name`                           | `Static Orders`                                                                                            |
    | `coverage.bt.stat.type`                           | `doc`                                                                                                      |
    | `coverage.bt.stat.cond`                           | `doc.meta_typ_id >= 100`                                                                                   |
    | `coverage.bt.stat.value`                          | `doc.meta_typ.intl_id`                                                                                     |
    | `coverage.bt.stat.universe`                       | `select intl_id from meta_typ where activ is not null and base_meta_typ_id is null and trx is null`        |
    | `ast.web.activeAvaloqConnection`                  | `true`                                                                                                     |
    | `ast.web.pathofgeckodriver`                       | `lib/selenium_dependencies/drivers-for-win/geckodriver.exe`                                                |
    | `ast.web.seleniumServerPort`                      | `4444`                                                                                                     |
    | `ast.web.exitOnSeleniumError`                     | `false`                                                                                                    |
    | `ast.web.capturePageScreenshotCommand`            | `captureEntirePageScreenshot`                                                                              |
    | `ast.web.linePrecedingTestFileName`               | `<tr><td><b>Test Suite</b></td></tr>`                                                                      |
    | `ast.web.seleniumSuiteExecutor`                   | `ch.sag.ast.selenium.SeleniumSuiteExecutor`                                                                |
    | `ast.web.pathofchromedriver`                      | `lib/selenium_dependencies/drivers-for-win/chromedriver.exe`                                               |
    | `ast.web.pathofiedriver`                          | `lib/selenium_dependencies/drivers-for-win/IEDriverServer.exe`                                             |
    | `ast.web.ffprofile`                               | `c:/ast/lib/fd7s2djw.sel`                                                                                  |
    | `log4j.rootLogger`                                | `INFO, Console, File`                                                                                      |
    | `log4j.appender.Console`                          | `org.apache.log4j.ConsoleAppender`                                                                         |
    | `log4j.appender.Console.layout`                   | `org.apache.log4j.PatternLayout`                                                                           |
    | `log4j.appender.Console.layout.ConversionPattern` | `[%t] - %m%n`                                                                                              |
    | `log4j.appender.Console.encoding`                 | `UTF-8`                                                                                                    |
    | `log4j.appender.File`                             | `org.apache.log4j.RollingFileAppender`                                                                     |
    | `log4j.appender.File.File`                        | `output/AST.log`                                                                                           |
    | `log4j.appender.File.layout`                      | `org.apache.log4j.PatternLayout`                                                                           |
    | `log4j.appender.File.layout.ConversionPattern`    | `[%d] [%t] %-5p - %m%n`                                                                                    |
    | `log4j.appender.File.MaxFileSize`                 | `10000KB`                                                                                                  |
    | `log4j.appender.File.MaxBackupIndex`              | `2`                                                                                                        |
    | `log4j.appender.File.encoding`                    | `UTF-8`                                                                                                    |
    | `ast.jira`                                        | `false`                                                                                                    |
    | `ast.hp_alm`                                      | `false`                                                                                                    |
    | `ast.base.db.model_properties`                    | `db.model.properties`                                                                                      |
    | `ast.base.use_inactive_classes`                   | `false`                                                                                                    |
    | `ast.pdf.dpi`                                     | `200`                                                                                                      |

To change a default, set the key in `ast-core.properties` (YAML file) or in `ast-core.property-overrides` (environment variables).

### Avaloq instances

Each entry of `ast-core.avaloq-instances` defines one Avaloq instance that can be selected when running tests:

| Field                         | Required                                   | Generated property                    |
|-------------------------------|--------------------------------------------|---------------------------------------|
| `name`                        | Yes                                        | Added to `avq.conn`                   |
| `host`                        | Yes                                        | `avq.conn.<name>.host`                |
| `port`                        | Yes, between 1 and 65535                   | `avq.conn.<name>.port`                |
| `sid` or `service-name`       | Exactly one of the two                     | `avq.conn.<name>.sid` or `avq.conn.<name>.service_name` |
| `user`                        | Yes                                        | `avq.conn.<name>.user`                |
| `password` or `password-secure` | Exactly one of the two                   | `avq.conn.<name>.password` or `avq.conn.<name>.password.secure` |

The instance names are shown in the application when you select the Avaloq instance to run the tests against.
They must be unique and may only contain letters, digits, `_` and `-`.

### Configuration via environment variables

All settings can be passed as environment variables, which is the recommended way when deploying with the [helm chart](deployment.md#using-env-and-envsecrets).
Because environment variable names lose the case and the special characters of a key, maps are passed as lists of key / value pairs, where the key is a value of the variable:

| Setting                              | Environment variables                                                                                                          |
|--------------------------------------|--------------------------------------------------------------------------------------------------------------------------------|
| `ast-core.configuration-source`      | `ASTCORE_CONFIGURATIONSOURCE`                                                                                                  |
| `ast-core.global-settings-overrides` | `ASTCORE_GLOBALSETTINGSOVERRIDES_<i>_KEY`, `ASTCORE_GLOBALSETTINGSOVERRIDES_<i>_VALUE`                                         |
| `ast-core.property-overrides`        | `ASTCORE_PROPERTYOVERRIDES_<i>_KEY`, `ASTCORE_PROPERTYOVERRIDES_<i>_VALUE`                                                     |
| `ast-core.avaloq-instances`          | `ASTCORE_AVALOQINSTANCES_<i>_NAME`, `_HOST`, `_PORT`, `_SID` or `_SERVICENAME`, `_USER`, `_PASSWORD` or `_PASSWORDSECURE`      |

`<i>` is the index in the list. Indexes start at `0` per list and must not have gaps, otherwise the application does not start.

`ast-core.global-settings` and `ast-core.properties` cannot be set through environment variables. The application does not start if a variable such as `ASTCORE_GLOBALSETTINGS_AST_USER1` or `ASTCORE_PROPERTIES_...` is set.
Use the `GLOBALSETTINGSOVERRIDES` and `PROPERTYOVERRIDES` variables instead. In `yaml` mode they are applied on top of an empty global settings base and the default properties, so a deployment that is configured only through environment variables works as well.

Example for the helm chart `Values.yaml`, with the password taken from a Kubernetes secret:
```yaml
env:
  ASTCORE_CONFIGURATIONSOURCE: yaml
  ASTCORE_GLOBALSETTINGSOVERRIDES_0_KEY: ast_user1
  ASTCORE_GLOBALSETTINGSOVERRIDES_0_VALUE: avaloq
  ASTCORE_GLOBALSETTINGSOVERRIDES_1_KEY: ast_bu1
  ASTCORE_GLOBALSETTINGSOVERRIDES_1_VALUE: AAA
  ASTCORE_PROPERTYOVERRIDES_0_KEY: ast.hp_alm.server
  ASTCORE_PROPERTYOVERRIDES_0_VALUE: https://alm.client.com
  ASTCORE_PROPERTYOVERRIDES_1_KEY: ast.readiness.enabled
  ASTCORE_PROPERTYOVERRIDES_1_VALUE: "no"
  ASTCORE_AVALOQINSTANCES_0_NAME: PROD_CH
  ASTCORE_AVALOQINSTANCES_0_HOST: 10.1.2.3
  ASTCORE_AVALOQINSTANCES_0_PORT: 1521
  ASTCORE_AVALOQINSTANCES_0_SID: AVQPRD
  ASTCORE_AVALOQINSTANCES_0_USER: ast

envSecrets:
  ASTCORE_AVALOQINSTANCES_0_PASSWORD:
    secretName: ast-secrets
    key: avq-prod-ch-password
```

!!! warning "Important"
    Quote values such as `yes`, `no`, `on` and `off` in YAML files, including the helm chart `Values.yaml`. Unquoted, YAML turns them into `true` and `false`.

### Configuration via a YAML file

If you provide your own Spring configuration file in YAML format (e.g. mounted from a config map or a secret and referenced in `SPRING_CONFIG_ADDITIONAL_LOCATION`, see [Using the spring additional configuration file](deployment.md#using-the-spring-additional-configuration-file)), you can define the maps directly:
```yaml
ast-core:
  configuration-source: yaml
  global-settings:
    ast_user1: "avaloq"
    ast_user2: "avaloq"
    ast_bu1: "AAA"
    ast_bu2: "AAA"
  properties:
    ast.base.threads: "8"
    ast.hp_alm: "true"
    ast.hp_alm.server: "https://alm.client.com"
  avaloq-instances:
    - name: INSTANCE_DEV
      host: 100.10.10.20
      port: 1523
      sid: sid
      user: k
      password: ${AVQ_INSTANCE_DEV_PASSWORD}
    - name: INSTANCE_PROD
      host: 100.10.10.21
      port: 1523
      service-name: avqprod
      user: k
      password: ${AVQ_INSTANCE_PROD_PASSWORD}
```
The `${...}` placeholders are resolved from environment variables, so the passwords can still come from Kubernetes secrets.
Keys in `properties` are merged with the default properties shipped with the application, so you only need to list the keys you want to add or change.
The environment variables described above can be combined with the YAML file, e.g. to override single values per environment.

### Order in which the values are applied

The files written for a script run are built in this order, where a later step overrides the keys of an earlier one:

1. `ast.globalsettings`: the base (uploaded file or `ast-core.global-settings`), then `ast-core.global-settings-overrides`.
2. `ast.properties`: the base (uploaded or mounted file, or the default properties merged with `ast-core.properties`), then the properties generated from `ast-core.avaloq-instances`, then `ast-core.property-overrides`.

In `file` mode, the generated and overridden keys are appended at the end of the uploaded file, each block under a comment such as `# Generated from ast-core.avaloq-instances`. AST Core uses the last occurrence of a key.

To see the result, use **View effective** for `ast.properties` and `ast.globalsettings` in the [Configuration](admin.md#configuration) section. Passwords and other secrets are shown as `****`.

### Validation

The application checks the configuration on startup and does not start if it is invalid, with an error message that names the wrong setting. It does not start when:

- A global settings key does not start with a letter or contains other characters than letters, digits, `_` and `-`.
- A property key contains other characters than letters, digits, `.`, `_` and `-`.
- An override has no key or no value, or a key appears more than once in the same list.
- An Avaloq instance is missing a required field, has an invalid port, sets both or none of `sid` / `service-name` or `password` / `password-secure`, or its name appears more than once.
- A list index is missing, e.g. `ASTCORE_PROPERTYOVERRIDES_1_KEY` is set without `ASTCORE_PROPERTYOVERRIDES_0_KEY`.
- `ast-core.global-settings` or `ast-core.properties` is set through environment variables.

In addition, the application logs on startup which source and which keys are used for both files, and logs warnings when:

- `ast-core.global-settings` is empty or no Avaloq instance is configured in `yaml` mode.
- `ast-core.properties-file-path` is set (in the application configuration or in the Admin UI) but ignored in `yaml` mode.
- `ast-core.global-settings` or `ast-core.properties` is set but ignored in `file` mode.
- The file at `ast-core.properties-file-path` does not exist in `file` mode.

### Migrating to the YAML configuration

To move an existing deployment from the uploaded or mounted files to the `yaml` mode:

1. Open the [Configuration](admin.md#configuration) section and use **View effective** for `ast.properties` and `ast.globalsettings` to see the configuration that is currently used. Secrets are masked, so take the passwords from their original source.
2. Move every Avaloq connection (`avq.conn` and `avq.conn.<name>.*`) to `ast-core.avaloq-instances` and store the passwords in Kubernetes secrets.
3. Move the global settings to `ast-core.global-settings` (YAML file) or `ast-core.global-settings-overrides` (environment variables).
4. Move the remaining properties that differ from the [default properties](#ast-core-properties) shipped with the application to `ast-core.properties` (YAML file) or `ast-core.property-overrides` (environment variables).
5. If a *Core properties file path* is saved in the Admin UI, reset it to the default. In `yaml` mode it is read-only and can only be reset after starting once in `file` mode again.
6. Set `ast-core.configuration-source` to `yaml` (`ASTCORE_CONFIGURATIONSOURCE: yaml`) and restart the application.
7. Check the startup log and compare **View effective** with the content from step 1.
8. Remove the mounted `ast.properties` (the `astPropertiesFileName` value of the helm chart and the related volume mounts) and `ast-core.properties-file-path`.

Steps 2 to 4 can also be done while still in `file` mode, because the Avaloq instances and the overrides are applied on top of the uploaded files in both modes.

## Optional files

### Report template files

Upload of these files is optional as default templates are provided.
The report template files (`report_template_for_html_report.xslt` and `report_template_for_excel_report.xls`) are used for customizing the content and format of Excel reports and HTML reports. For more information on report customization, see the [Reports](reports.md) documentation.
You can upload the report template files in the [Configuration](admin.md#configuration) section.
