# Profiles

`ProfilesApi` manages profiles and their versions, including input discovery, creation, updates, and deletion.

## Example: list profiles

First create the configured `api_client` from the [README](../README.md#configure-and-make-a-request). Then run:

```python
import swagger_client

api = swagger_client.ProfilesApi(api_client)
print(api.get_all_profiles())
```

This lists profiles. Optional `engine` and `type` arguments can filter the results.

## Operations

Paths are relative to `/era/v0.9`. See the [generated API class](../ndb_client/swagger_client/api/profiles_api.py) for parameters, model types, and return values.

| Method | HTTP endpoint | Purpose |
| --- | --- | --- |
| `get_all_profiles` | `GET /profiles` | List profiles. |
| `get_input_file` | `GET /profiles/input-file` | Get input for creating a profile. |
| `get_latest_profile_version` | `GET /profiles/{profile_id}/versions/latest` | Get the latest profile version. |
| `get_profile_version` | `GET /profiles/{profile_id}/versions/{version-id}` | Get a profile version. |
| `create_profile` | `POST /profiles` | Create a profile. |
| `create_profile_version` | `POST /profiles/{profile_id}/versions` | Create a profile version. |
| `update_profile` | `PUT /profiles/{profile_id}` | Update a profile. |
| `update_profile_version` | `PUT /profiles/{profile_id}/versions/{version-id}` | Update a profile version. |
| `delete_profile` | `DELETE /profiles/{profile_id}` | Delete a profile. |
| `delete_profile_version` | `DELETE /profiles/{profile_id}/versions/{version-id}` | Delete a profile version. |
