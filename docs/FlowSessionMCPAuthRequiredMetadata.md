# FlowSessionMCPAuthRequiredMetadata

Safe per-user MCP OAuth authorization prompt metadata.  Deliberately excludes access tokens, refresh tokens, PKCE verifiers, and provider client credentials — and, since the event is polled by readers who present nothing but a session id, the authorization URL too. The card fetches that from ``GET /v2/mcp_connectors/oauth/requests/{request_id}/url``, which is authenticated and answers only the user the request was minted for.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**auth_request_id** | **string** |  | [default to undefined]
**connector_id** | **string** |  | [default to undefined]
**connector_name** | **string** |  | [default to undefined]
**provider_label** | **string** |  | [optional] [default to undefined]
**authorization_url** | **string** |  | [optional] [default to '']
**expires_at** | **string** |  | [default to undefined]

## Example

```typescript
import { FlowSessionMCPAuthRequiredMetadata } from 'flowhunt';

const instance: FlowSessionMCPAuthRequiredMetadata = {
    auth_request_id,
    connector_id,
    connector_name,
    provider_label,
    authorization_url,
    expires_at,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
