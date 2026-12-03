# Clones

`ClonesApi` retrieves, updates, refreshes, and deregisters database clones. Clone creation is exposed by [Time Machines](./time-machines.md).

## Example: list clones

First create the configured `api_client` from the [README](../README.md#configure-and-make-a-request). Then run:

```python
import swagger_client

api = swagger_client.ClonesApi(api_client)
print(api.get_all_clones(detailed=True))
```

This lists clones with detailed information.

## Operations

Paths are relative to `/era/v0.9`. See the [generated API class](../ndb_client/swagger_client/api/clones_api.py) for parameters, model types, and return values.

| Method | HTTP endpoint | Purpose |
| --- | --- | --- |
| `get_all_clones` | `GET /clones` | List clones. |
| `get_clone` | `GET /clones/{clone_id}` | Retrieve a clone. |
| `get_input_file_for_clone_refresh_operation` | `GET /clones/refresh/{database_engine}/input-file` | Get input for a clone refresh. |
| `push_refresh_clone_work` | `POST /clones/{clone_id}/refresh` | Start a clone refresh. |
| `update_clone` | `PATCH /clones/{clone_id}` | Update a clone. |
| `deregister_clone` | `DELETE /clones/{clone_id}` | Deregister a clone. |
