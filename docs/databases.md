# Databases

`DatabasesApi` manages registered and provisioned databases, including provisioning, registration, updates, restoration, and deregistration.

## Example: list databases

First create the configured `api_client` from the [README](../README.md#configure-and-make-a-request). Then run:

```python
import swagger_client

api = swagger_client.DatabasesApi(api_client)
print(api.get_all_databases(detailed=True))
```

This retrieves registered and provisioned databases with detailed information.

## Operations

Paths are relative to `/era/v0.9`. See the [generated API class](../ndb_client/swagger_client/api/databases_api.py) for parameters, model types, and return values.

| Method | HTTP endpoint | Purpose |
| --- | --- | --- |
| `get_all_databases` | `GET /databases` | List databases; optionally filter or load details. |
| `get_database` | `GET /databases/{database_id}` | Retrieve a database. |
| `get_input_file_for_add_application` | `GET /app_types/{database_engine}/register/input-file` | Get registration input for an application. |
| `get_input_file_for_provision_application` | `GET /app_types/{database_engine}/provision/input-file` | Get provisioning input for an application. |
| `push_provision_work` | `POST /databases/provision` | Provision a database. |
| `push_register_database` | `POST /databases/register` | Register an existing database. |
| `push_restore_database` | `POST /databases/{database_id}/restore` | Restore a database. |
| `update_database` | `PATCH /databases/{database_id}` | Update a database. |
| `deregister_database` | `DELETE /databases/{database_id}` | Deregister a database. |
