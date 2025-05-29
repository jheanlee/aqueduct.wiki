documentation version: `0.2.0`

## Server
### General

Subcommands: [run](#run), [token](#token), [web-user](#web-user)

| flag/option   | type   | default           | description                                                                                                                                                                      |
|---------------|--------|-------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| -h, --help    | -      | -                 | help message                                                                                                                                                                     |
| -v,--verbose  | int    | 20                | output information detail level<br/>daemon logs have a mask of max(30, verbose_level)<br/>`Debug: 10`<br/>`Info: 20`<br/>`Notice/Warning: 30`<br/>`Error: 40`<br/>`Critical: 50` |
| -d,--database | string | ./aqueduct.sqlite | path to database file                                                                                                                                                            |

#### run

| flag/option               | type   | default                                        | description                                                                                                                   |
|---------------------------|--------|------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------|
| -h,--help                 | -      | -                                              | help message                                                                                                                  |
| -D,--daemon-mode          | -      | -                                              | disables stdout and uses syslog/os_log                                                                                        |
| --ssl-private-key         | string | ./credentials/aqueduct-ssl-private.pem         | path to a private key file used for TLS encryption                                                                            |
| --ssl-cert                | string | ./credentials/aqueduct-ssl-cert                | path to a certification file used for TLS encryption                                                                          |
| --jwt-access-private-key  | string | ./credentials/aqueduct-jwt-access-private.pem  | path to a private key file used for JWT encoding (access token)                                                               |
| --jwt-access-public-key   | string | ./credentials/aqueduct-jwt-access-public.pem   | path to a public key file used for JWT decoding (access token)                                                                |
| --jwt-refresh-private-key | string | ./credentials/aqueduct-jwt-refresh-private.pem | path to a private key file used for JWT encoding (refresh token)                                                              |
| --jwt-refresh-public-key  | string | ./credentials/aqueduct-jwt-refresh-public.pem  | path to a public key file used for JWT decoding (refresh token)                                                               |
| -p,--control              | int    | 30330                                          | client will connect via 0.0.0.0:\<port\>                                                                                      |
| -s,--port-start           | int    | 51000                                          | proxy port of the first client will be \<port\>, <br/>the last being (\<port\> + port-limit - 1)                              |
| -l,--port-limit           | int    | 200                                            | proxy ports will have a limit of <count> ports                                                                                |
| --proxy-timeout           | int    | 1                                              | the time (ms) poll() waits when no data is available <br/>(smaller value means more frequent switch between user and service) |

#### token

Subcommands: [new](#new), [remove](#remove), [list](#list)

| flag/option | type | default | description  |
|-------------|------|---------|--------------|
| -h, --help  | -    | -       | help message |

##### new

| flag/option | type           | default      | description                                              |
|-------------|----------------|--------------|----------------------------------------------------------|
| -h, --help  | -              | -            | help message                                             |
| -n, --name  | string         | - (required) | name (id) of the token you want to modify                |
| --notes     | string         | - (optional) | notes for this token                                     |
| --expiry    | int (0 - 3650) | 100          | days until the expiry of the token,<br/> 0 for no expiry |

##### remove

| flag/option | type   | default      | description                               |
|-------------|--------|--------------|-------------------------------------------|
| -h, --help  | -      | -            | help message                              |
| -n, --name  | string | - (required) | name (id) of the token you want to remove |

##### list

| flag/option | type | default | description  |
|-------------|------|---------|--------------|
| -h, --help  | -    | -       | help message |

#### web-user

Subcommands: [new](#new-1), [modify](#modify), [remove](#remove-1)

##### new

| flag/option | type | default | description  |
|-------------|------|---------|--------------|
| -h, --help  | -    | -       | help message |

##### modify

| flag/option | type | default | description  |
|-------------|------|---------|--------------|
| -h, --help  | -    | -       | help message |

##### remove

| flag/option | type | default | description  |
|-------------|------|---------|--------------|
| -h, --help  | -    | -       | help message |

## Client

### General

| flag/option        | type   | default      | description                                                                                                                                                                      |
|--------------------|--------|--------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| -h, --help         | -      | -            | help message                                                                                                                                                                     |
| -v,--verbose       | int    | 20           | output information detail level<br/>daemon logs have a mask of max(30, verbose_level)<br/>`Debug: 10`<br/>`Info: 20`<br/>`Notice/Warning: 30`<br/>`Error: 40`<br/>`Critical: 50` |
| -t, --token        | string | - (optional) | token used to access server (only recommended on trusted machine)                                                                                                                |
| -D,--daemon-mode   | -      | -            | disables stdout and uses syslog/os_log                                                                                                                                           |
| -H, --host-addr    | string | 0.0.0.0      | the host running `aqueduct-server`, accepts ipv4 and domain name                                                                                                                 |
| -P, --host-port    | int    | 30330        | control port of the host                                                                                                                                                         |
| -s, --service-addr | string | 0.0.0.0      | the service to be tunnelled                                                                                                                                                      |
| -p, --service-port | int    | - (required) | port of the service                                                                                                                                                              | 
| --proxy-timeout    | int    | 1            | the time (ms) poll() waits when no data is available <br/>(smaller value means more frequent switch between host and service)                                                    |
