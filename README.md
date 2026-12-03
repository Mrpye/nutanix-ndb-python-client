# Nutanix NDB Python Client

A generated Python client for the [Nutanix Database Service (NDB)](https://www.nutanix.com/products/database-service) REST API. It provides API classes and request/response models for managing NDB resources from Python.

## Why use a generated client?

A client wrapper turns REST endpoints into language-native methods and models, reducing the need to construct HTTP requests and handle responses by hand. Generating it from the API specification also provides a consistent starting point for working with the available endpoints.

The same Swagger document can be used with Swagger Codegen to generate clients for other supported programming languages. Select the desired language with the generator's `-l` option; the client in this repository is generated for Python.

> [!IMPORTANT]
> This is not an official Nutanix NDB Python client.

> [!NOTE]
> This client was generated from the NDB API v0.9 specification in [`swagger_api_scheme/swagger_ndb.json`](./swagger_api_scheme/swagger_ndb.json). Use the API Explorer on your NDB instance to confirm that its API version and available operations match this client.

## API coverage

The `swagger_client` package exports API classes and associated models. Each resource guide lists its generated methods and includes a read-only example:

| Resource | Guide |
| --- | --- |
| Databases | [Databases](./docs/databases.md) |
| Time Machines | [Time Machines](./docs/time-machines.md) |
| Snapshots | [Snapshots](./docs/snapshots.md) |
| Clones | [Clones](./docs/clones.md) |
| Profiles | [Profiles](./docs/profiles.md) |
| Database Servers | [Database Servers](./docs/database-servers.md) |
| Database Server Physical Clusters | [Database Server Physical Clusters](./docs/database-server-physical-clusters.md) |
| SLAs | [SLAs](./docs/slas.md) |
| Operations | [Operations](./docs/operations.md) |
| Alerts | [Alerts](./docs/alerts.md) |
| NDB Resources | [NDB Resources](./docs/ndb-resources.md) |
| Tags | [Tags](./docs/tags.md) |
| Clusters | [Clusters](./docs/clusters.md) |

## Requirements

- Python
- Network access to an NDB instance and credentials authorized for the operations you call

## Install

Create and activate a virtual environment, then install the client from this repository:

```shell
python -m venv .venv
```

```powershell
# Windows PowerShell
.\.venv\Scripts\Activate.ps1
```

```shell
# macOS or Linux
source .venv/bin/activate
```

```shell
python -m pip install ./ndb_client
```

The import package is `swagger_client`.

## Configure and make a request

Set credentials in your environment rather than storing them in source code. Set `NDB_HOST` to the NDB server name (and port, if required by your deployment), without a trailing slash.

```shell
# PowerShell
$env:NDB_HOST = "https://ndb.example.com"
$env:NDB_USERNAME = "your-username"
$env:NDB_PASSWORD = "your-password"
```

```shell
# macOS or Linux
export NDB_HOST="https://ndb.example.com"
export NDB_USERNAME="your-username"
export NDB_PASSWORD="your-password"
```

The example below uses HTTP Basic authentication and lists databases:

```python
import os

import swagger_client

configuration = swagger_client.Configuration()
configuration.host = os.environ["NDB_HOST"].rstrip("/") + "/era/v0.9"
configuration.username = os.environ["NDB_USERNAME"]
configuration.password = os.environ["NDB_PASSWORD"]

api_client = swagger_client.ApiClient(configuration)
databases_api = swagger_client.DatabasesApi(api_client)

for database in databases_api.get_all_databases():
    print(database)
```

The generated client also supports an NDB token in the `Authorization` header. Configure either Basic authentication or token authentication:

```python
configuration.api_key["Authorization"] = os.environ["NDB_TOKEN"]
```

Pass the configured `configuration` to `ApiClient` as in the example above. Add an authorization prefix to the token only if your NDB instance requires one:

```python
configuration.api_key_prefix["Authorization"] = "Bearer"
```

> [!IMPORTANT]
> TLS certificate verification is enabled by default. For self-signed or private certificates, configure `configuration.ssl_ca_cert` with the appropriate trusted CA certificate. Avoid disabling certificate verification in production.

## Build the client from scratch

The repository includes an NDB API v0.9 Swagger document, but you can download a fresh document from your NDB instance:

1. Log in to NDB and select **REST API Explorer** from the top-right dropdown.

   ![Opening the NDB REST API Explorer](./docs/images/ndb_swagger_doc_link.png)

2. Right-click the document link at the top of the API Explorer and save it as `swagger_api_scheme/swagger_ndb.json`.

   ![Downloading the API Swagger document](./docs/images/api_swagger_scheme.png)

Install Java and download the [Swagger Codegen CLI](https://github.com/swagger-api/swagger-codegen) JAR. The checked-in client records Swagger Codegen version **3.0.85** in [`ndb_client/.swagger-codegen/VERSION`](./ndb_client/.swagger-codegen/VERSION). Place the JAR in the repository root as `swagger-codegen-cli.jar`, or adjust the command to its actual path.

From the repository root, generate the Python client:

```shell
java -jar swagger-codegen-cli.jar generate -i swagger_api_scheme/swagger_ndb.json -l python -o ndb_client
```

> [!WARNING]
> Generating into `ndb_client` can overwrite existing generated files. Use a different output directory if you want to inspect the result first. A different NDB API document or generator version may produce a different client.

Install the generated client as described in [Install](#install). The repository also includes [`build_client_from_swagger.bat`](./build_client_from_swagger.bat) for running the same generation command on Windows.
