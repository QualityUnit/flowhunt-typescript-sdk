# AmICitedMCPClientConnection

One client currently holding a live OAuth grant on this workspace.  Carries no token material — only what identifies the client to a human and the id needed to revoke it. ``client_name`` is what the client called itself at registration, so it is untrusted display text; the frontend renders it as text and never as markup.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**connection_id** | **string** |  | [default to undefined]
**client_id** | **string** |  | [default to undefined]
**client_name** | **string** |  | [default to undefined]
**dynamically_registered** | **boolean** |  | [default to undefined]
**scope** | **string** |  | [default to undefined]
**connected_at** | **string** |  | [default to undefined]
**last_refreshed_at** | **string** |  | [default to undefined]
**expires_at** | **string** |  | [default to undefined]

## Example

```typescript
import { AmICitedMCPClientConnection } from 'flowhunt';

const instance: AmICitedMCPClientConnection = {
    connection_id,
    client_id,
    client_name,
    dynamically_registered,
    scope,
    connected_at,
    last_refreshed_at,
    expires_at,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
