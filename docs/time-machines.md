# Time Machines

`TimeMachinesApi` works with time machines and their snapshots, clones, and related operations.

## Example: list time machines

First create the configured `api_client` from the [README](../README.md#configure-and-make-a-request). Then run:

```python
import swagger_client

api = swagger_client.TimeMachinesApi(api_client)
print(api.get_all_time_machines(detailed=True))
```

This lists time machines with detailed information.

## Operations

Paths are relative to `/era/v0.9`. See the [generated API class](../ndb_client/swagger_client/api/time_machines_api.py) for parameters, model types, and return values.

| Method | HTTP endpoint | Purpose |
| --- | --- | --- |
| `get_all_time_machines` | `GET /tms` | List time machines. |
| `get_time_machines` | `GET /tms/{timemachine_id}` | Retrieve a time machine. |
| `get_candidate_dbservers_for_time_machine` | `GET /tms/{timemachine_id}/candidate-dbservers` | List candidate database servers. |
| `get_clones_for_time_machine` | `GET /tms/{timemachine_id}/clones` | List clones for a time machine. |
| `get_input_file_for_clone_operation` | `GET /tms/{timemachine_id}/clones/input-file` | Get clone-operation input by time machine ID. |
| `get_input_file_for_clone_operation_by_tm_name` | `GET /tms/name/{timemachine_name}/clones/input-file` | Get clone-operation input by time machine name. |
| `get_time_machine_capability` | `GET /tms/{timemachine_id}/capability` | Retrieve time machine capabilities. |
| `push_clone_work` | `POST /tms/{timemachine_id}/clones` | Create a clone. |
| `push_log_catchup_work` | `POST /tms/{timemachine_id}/log-catchups` | Start log catch-up. |
| `push_snapshot_work` | `POST /tms/{timemachine_id}/snapshots` | Take a snapshot. |
| `pause_time_machine` | `PATCH /tms/{timemachine_id}/pause` | Pause a time machine. |
| `resume_time_machine` | `PATCH /tms/{timemachine_id}/resume` | Resume a time machine. |
| `update_time_machine` | `PATCH /tms/{timemachine_id}` | Update a time machine. |
| `delete_time_machine` | `DELETE /tms/{timemachine_id}` | Delete a time machine. |
| `delete_snapshot` | `DELETE /snapshots/{snapshot_id}` | Delete a snapshot. |
