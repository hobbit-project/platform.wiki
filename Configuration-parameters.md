The platform offers several parameters that can be used for configuring it. On this page, the single parameters are listed together with their meaning.

### docker-compose.yml

The `docker-compose.yml` file is used to start the platform. It contains the definition of the single components and the parameters the components have.

#### Environment variables

| Component | Parameter | Value | Meaning |
|--|--|--|--|
| platform-controller | `DOCKER_HOST` | Locator | The location of the Docker daemon the platform will use for creating, stopping and observing containers. |
| platform-controller | `HOBBIT_REDIS_HOST` | Host name | Host name of Redis. |
| platform-controller | `GITLAB_USER` | Gitlab user name | The user name used to access the [central repo of the platform](http://git.project-hobbit.eu). If it is not available, the local platform can not access benchmarks or systems from the central repository. |
| platform-controller | `GITLAB_EMAIL` | Gitlab user mail address | The users mail address used in the central repository. |
| platform-controller | `GITLAB_TOKEN` | Gitlab user security token | The users security token used to access the central repository. |
| platform-controller | `LOGGING_GELF_ADDRESS_KEY`| URL | Setting a URL enables the logging via [gelf logging driver](https://docs.docker.com/engine/admin/logging/overview/) for all containers created by the platform. |
| platform-controller | `DEPLOY_ENV` | `production`, `testing` or `develop` | Type of deployment. A `production` deployment (default) will remove all containers created by the platform. When set to `testing` the platform will remove only containers that exit with an exit code `0`. Components with a different exit code are not removed and can be inspected by the user later on. When set to `develop` no containers will be removed by the platform. |
| platform-controller | `DOCKER_AUTOPULL` | `0` or `1` | If this flag is set to `1` the platform will automatically pull the latest image of a container from the central repository. For local development, it may be necessary to turn this off by setting it to `0`. (default `1`) |
| platform-controller | `CONTAINER_PARENT_CHECK` | `0` or `1` | If this flag is set to `1` the platform will only accept container creation requests that are comming from known containers. For local development, it may be necessary to turn this off by setting it to `0`. (default `1`) |
| gui | `KEYCLOAK_AUTH_URL` | URL | The URL with which the Keycloak user management can be accessed from the users browser. |
| gui | `KEYCLOAK_DIRECT_URL` | URL | The URL with which the Keycloak user management can be directly accessed by the gui component. |
| gui | `CHECK_REALM_URL` | `true` or `false`| With this flag, the realm check can be turned off. It has to be set to `false` if the `KEYCLOAK_AUTH_URL` and `KEYCLOAK_DIRECT_URL` are different. (default `true`) |
| storage-service| `SPARQL_ENDPOINT_URL` | URL | The URL of the SPARQL endpoint used to store data. |
| storage-service| `SPARQL_ENDPOINT_USERNAME` | User name | The user name used to authenticate the service at the SPARQL endpoint. |
| storage-service| `SPARQL_ENDPOINT_PASSWORD` | Password | The password used to authenticate the service at the SPARQL endpoint. |
| platform-controller, gui, analysis, storage-service | `HOBBIT_RABBIT_HOST` | Host name | Host name of the RabbitMQ broker used for the communication with other components. |

#### Volumes

| Component | Volume | Meaning |
|--|--|--|
| platform-controller | `/var/run/docker.sock` | Should be mounted to the socket of the Docker daemon if `DOCKER_HOST` is set to `unix:///var/run/docker.sock`. |
| platform-controller | `/usr/src/app/config` | (Optional) A directory containing the [`config.yml`](https://github.com/hobbit-project/platform/wiki/Configuration-parameters#controller-config) file.
| keycloak | `/opt/jboss/keycloak/standalone/data/db` | Should be mounted to the directory containing the database of Keycloak. |
| virtuoso | `/opt/virtuoso-opensource/var/lib/virtuoso/db` | Should be mounted to the directory containing the database of Virtuoso. |

### storage-init.sh

The [`storage-init.sh`](https://github.com/hobbit-project/platform/blob/master/config/db/storage-init.sh) script is used to initialize the Virtuoso storage. The following lines can be adapted to set the passwords of the `HobbitPlatform` and the `dba` user.
```
# Setup the HOBBIT Platform user
/opt/virtuoso-opensource/bin/isql 1111 dba dba exec="DB.DBA.USER_CREATE ('HobbitPlatform', 'Password'); GRANT SPARQL_UPDATE TO "HobbitPlatform";"

...

# Finally, change the 'dba' password
/opt/virtuoso-opensource/bin/isql 1111 dba dba exec="user_set_password ('dba', 'Password');"
```
Please note that the script can be executed only once with a newly created Virtuoso database because the last command changes the password of the `dba` user which is used to execute all the commands in the script.

### Controller config
The controller can be configured in more detail using the `config.yaml` file that can be mounted to the platform controller container as described in the [Volumes section](https://github.com/hobbit-project/platform/wiki/Configuration-parameters#volumes).

#### Benchmark-specific timeouts
For single benchmarks, the timouts can be configured in the following way
```yaml
timeouts:
  'http://example.org/ExampleBenchmark': # benchmark URL
    benchmark: 2400000 # in ms
    challenge: 2400000 # in ms
```
For every benchmark, there can be two timeouts. One for the benchmark when it is executed in the "normal" way and a second timeout for the benchmark when it is used for a challenge.

### Frontend
The frontend is split in two different components: an angular frontend and a Java backend. The Java backend is configured using environment variables. Yet, as angular can not be configured via environment variables, a manual configuration may be necessary. _For any user that just wants to use the default configuration no config changes are necessary!_

The frontend is configured [here](https://github.com/hobbit-project/platform/blob/master/hobbit-gui/gui-client/src/environments/environment.prod.ts). The only important configuration is `backendUrl`. This options specifies where the Java backend is deployed. If the frontend is bundled with the backend, an empty string has to be provided. Yet, if the backend is deployed somewhere else, specify the according url here, e.g. `localhost:8080`. 