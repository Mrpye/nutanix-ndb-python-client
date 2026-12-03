# NDB Resources

`NDBResourcesApi` manages network resources used by NDB, including VLANs and their IP address pools.

## Example: retrieve VLANs

First create the configured `api_client` from the [README](../README.md#configure-and-make-a-request). Then run:

```python
import swagger_client

api = swagger_client.NDBResourcesApi(api_client)
print(api.get_vlans())
```

This retrieves VLAN information. Optional filters include `id` and `name`.

## Operations

Paths are relative to `/era/v0.9`. See the [generated API class](../ndb_client/swagger_client/api/ndb_resources_api.py) for parameters, model types, and return values.

| Method | HTTP endpoint | Purpose |
| --- | --- | --- |
| `get_vlans` | `GET /resources/networks` | Retrieve VLANs. |
| `validate_gateway_ip` | `GET /resources/networks/validate-gateway` | Validate a gateway IP address. |
| `add_vlan` | `POST /resources/networks` | Add a VLAN. |
| `update_vlan` | `PUT /resources/networks/{vlan_id}` | Update a VLAN. |
| `delete_vlan` | `DELETE /resources/networks/{vlan_id}` | Delete a VLAN. |
| `add_ip_address_pools` | `POST /resources/networks/{vlan_id}/ip-pool` | Add IP address pools to a VLAN. |
| `remove_ip_address_pools` | `DELETE /resources/networks/{vlan_id}/ip-pool` | Remove IP address pools from a VLAN. |
