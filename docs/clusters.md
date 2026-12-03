# Clusters

`ClustersApi` retrieves and manages NDB clusters and supported cloud types. For database server physical clusters, see [Database Server Physical Clusters](./database-server-physical-clusters.md).

## Example: list clusters

First create the configured `api_client` from the [README](../README.md#configure-and-make-a-request). Then run:

```python
import swagger_client

api = swagger_client.ClustersApi(api_client)
print(api.get_all_clusters())
```

This retrieves the list of clusters.

## Operations

Paths are relative to `/era/v0.9`. See the [generated API class](../ndb_client/swagger_client/api/clusters_api.py) for parameters, model types, and return values.

| Method | HTTP endpoint | Purpose |
| --- | --- | --- |
| `get_all_clusters` | `GET /clusters` | List clusters. |
| `get_all_supported_cloud_types` | `GET /clusters/supported-clouds` | List supported cloud types. |
| `get_cluster` | `GET /clusters/{cluster_id}` | Retrieve a cluster by ID. |
| `get_cluster_by_name` | `GET /clusters/name/{cluster_name}` | Retrieve a cluster by name. |
| `update_cluster` | `PUT /clusters/{cluster_id}` | Update a cluster. |
| `delete_cluster` | `DELETE /clusters/{cluster_id}` | Delete a cluster. |
