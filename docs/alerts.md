# Alerts

`AlertsApi` retrieves and updates alerts, alert policies, and the alert purge policy.

## Example: list alerts

First create the configured `api_client` from the [README](../README.md#configure-and-make-a-request). Then run:

```python
import swagger_client

api = swagger_client.AlertsApi(api_client)
print(api.get_all_alerts())
```

This retrieves the list of alerts. Optional filters include `resolved` and `time_interval`.

## Operations

Paths are relative to `/era/v0.9`. See the [generated API class](../ndb_client/swagger_client/api/alerts_api.py) for parameters, model types, and return values.

| Method | HTTP endpoint | Purpose |
| --- | --- | --- |
| `get_all_alerts` | `GET /alerts` | List alerts. |
| `get_alert_by_id` | `GET /alerts/{alertId}` | Retrieve an alert by ID. |
| `get_all_alert_policies` | `GET /alerts/policy` | List alert policies. |
| `get_alert_policy_by_id` | `GET /alerts/policy/{alertPolicyId}` | Retrieve an alert policy by ID. |
| `get_alert_policy_by_name` | `GET /alerts/policy/name/{alertPolicyName}` | Retrieve an alert policy by name. |
| `get_purge_policy` | `GET /alerts/purgeInterval` | Retrieve the alert purge policy. |
| `update_alert` | `PUT /alerts/{alertId}` | Update an alert. |
| `update_alert_policy` | `PUT /alerts/policy/{alertPolicyId}` | Update an alert policy. |
| `update_alerts_bulk` | `PUT /alerts` | Resolve or acknowledge alerts in bulk. |
| `update_purge_policy` | `PUT /alerts/purgeInterval` | Update the alert purge policy. |
