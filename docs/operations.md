# Operations

`OperationsApi` retrieves NDB operations, summaries, and operation definitions.

## Example: list operations

First create the configured `api_client` from the [README](../README.md#configure-and-make-a-request). Then run:

```python
import swagger_client

api = swagger_client.OperationsApi(api_client)
print(api.get_all_operations())
```

This retrieves the list of operations. The method accepts optional filters such as `days`.

## Operations

Paths are relative to `/era/v0.9`. See the [generated API class](../ndb_client/swagger_client/api/operations_api.py) for parameters, model types, and return values.

| Method | HTTP endpoint | Purpose |
| --- | --- | --- |
| `get_all_operations` | `GET /operations` | List operations. |
| `get_era_operations_short_info` | `GET /operations/short-info` | Retrieve short operation information. |
| `get_operation_definition` | `GET /operations/{operation_id}` | Retrieve an operation definition by ID. |
