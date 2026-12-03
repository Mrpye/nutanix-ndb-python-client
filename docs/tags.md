# Tags

`TagsApi` manages NDB tags, including retrieval, creation, updates, and deletion.

## Example: list tags

First create the configured `api_client` from the [README](../README.md#configure-and-make-a-request). Then run:

```python
import swagger_client

api = swagger_client.TagsApi(api_client)
print(api.get_tags())
```

This lists tags. Optional filters include `entity_type`, `id`, and `name`.

## Operations

Paths are relative to `/era/v0.9`. See the [generated API class](../ndb_client/swagger_client/api/tags_api.py) for parameters, model types, and return values.

| Method | HTTP endpoint | Purpose |
| --- | --- | --- |
| `get_tags` | `GET /tags` | List tags. |
| `create_tag` | `POST /tags` | Create a tag. |
| `update_tag` | `PUT /tags/{id}` | Update a tag. |
| `delete_tag` | `DELETE /tags/{id}` | Delete a tag. |
