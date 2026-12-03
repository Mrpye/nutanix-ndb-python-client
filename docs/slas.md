# SLAs

`SLAsApi` manages NDB service-level agreements (SLAs), including retrieval, creation, updates, and deletion.

## Example: list SLAs

First create the configured `api_client` from the [README](../README.md#configure-and-make-a-request). Then run:

```python
import swagger_client

api = swagger_client.SLAsApi(api_client)
print(api.get_all_slas())
```

This retrieves the available SLAs.

## Operations

Paths are relative to `/era/v0.9`. See the [generated API class](../ndb_client/swagger_client/api/slas_api.py) for parameters, model types, and return values.

| Method | HTTP endpoint | Purpose |
| --- | --- | --- |
| `get_all_slas` | `GET /slas` | List SLAs. |
| `get_sla` | `GET /slas/{sla_id}` | Retrieve an SLA by ID. |
| `get_slaby_name` | `GET /slas/name/{sla_name}` | Retrieve an SLA by name. |
| `create_sla` | `POST /slas` | Create an SLA. |
| `update_sla` | `PUT /slas/{sla_id}` | Update an SLA. |
| `delete_sla_template` | `DELETE /slas/{sla_id}` | Delete an SLA template. |
