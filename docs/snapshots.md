# Snapshots

`SnapshotsApi` retrieves snapshots and the files protected in them. Snapshot creation and deletion are exposed by [Time Machines](./time-machines.md).

## Example: list snapshots

First create the configured `api_client` from the [README](../README.md#configure-and-make-a-request). Then run:

```python
import swagger_client

api = swagger_client.SnapshotsApi(api_client)
print(api.get_all_snapshots())
```

This retrieves the list of snapshots. The method also accepts a comma-separated `database_ids` filter.

## Operations

Paths are relative to `/era/v0.9`. See the [generated API class](../ndb_client/swagger_client/api/snapshots_api.py) for parameters, model types, and return values.

| Method | HTTP endpoint | Purpose |
| --- | --- | --- |
| `get_all_snapshots` | `GET /snapshots` | List snapshots. |
| `get_snapshot` | `GET /snapshots/{snapshot_id}` | Retrieve a snapshot. |
| `get_snapshot_files` | `GET /snapshots/{snapshot_id}/files` | Retrieve files protected in a snapshot. |
