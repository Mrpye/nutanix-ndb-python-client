# Database Servers

`DatabaseServersApi` manages NDB database servers, including registration, provisioning, patching, updates, and deregistration.

## Example: list database servers

First create the configured `api_client` from the [README](../README.md#configure-and-make-a-request). Then run:

```python
import swagger_client

api = swagger_client.DatabaseServersApi(api_client)
print(api.get_all_db_servers(detailed=True))
```

This lists database servers with detailed information.

## Operations

Paths are relative to `/era/v0.9`. See the [generated API class](../ndb_client/swagger_client/api/database_servers_api.py) for parameters, model types, and return values.

| Method | HTTP endpoint | Purpose |
| --- | --- | --- |
| `get_all_db_servers` | `GET /dbservers` | List database servers. |
| `get_db_server` | `GET /dbservers/{dbserver_id}` | Retrieve a database server. |
| `provision_db_server` | `POST /dbservers/provision` | Provision a database server. |
| `register_db_server` | `POST /dbservers/register` | Register an existing database server. |
| `patch_db_server` | `POST /dbservers/{dbserver_id}/patch` | Patch a database server. |
| `update_database_server` | `PUT /dbservers/{dbserver_id}` | Update a database server. |
| `deregister_host` | `DELETE /dbservers/{dbserver_id}` | Deregister a host. |
