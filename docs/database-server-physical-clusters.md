# Database Server Physical Clusters

`DatabaseServerPhysicalClustersApi` manages database server physical clusters, including registration, provisioning, patching, updates, and deregistration.

## Example: list database server clusters

First create the configured `api_client` from the [README](../README.md#configure-and-make-a-request). Then run:

```python
import swagger_client

api = swagger_client.DatabaseServerPhysicalClustersApi(api_client)
print(api.get_all_db_server_clusters(detailed=True))
```

This lists database server clusters with detailed information.

## Operations

Paths are relative to `/era/v0.9`. See the [generated API class](../ndb_client/swagger_client/api/database_server_physical_clusters_api.py) for parameters, model types, and return values.

| Method | HTTP endpoint | Purpose |
| --- | --- | --- |
| `get_all_db_server_clusters` | `GET /dpcs` | List database server clusters. |
| `get_db_server_cluster` | `GET /dpcs/{dbserver-cluster-id}` | Retrieve a database server cluster. |
| `provision_db_server_cluster` | `POST /dpcs/provision` | Provision a database server cluster. |
| `register_db_server_cluster` | `POST /dpcs/register` | Register a database server cluster. |
| `patch_db_server_cluster` | `POST /dpcs/{dbserver-cluster-id}/patch` | Patch a database server cluster. |
| `update_db_server_cluster_partially` | `PUT /dpcs/{dbserver-cluster-id}` | Partially update a database server cluster. |
| `deregister_db_server_cluster` | `DELETE /dpcs/{dbserver-cluster-id}` | Deregister a database server cluster. |
