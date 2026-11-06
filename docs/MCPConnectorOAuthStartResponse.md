# MCPConnectorOAuthStartResponse

Safe UI payload for one per-user authorization request.  Deliberately carries no access/refresh token, authorization code, PKCE verifier, client secret, or raw provider response — the same contract the ``mcp_auth_required`` flow event is held to.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**auth_request_id** | **string** |  | [default to undefined]
**connector_id** | **string** |  | [default to undefined]
**connector_name** | **string** |  | [default to undefined]
**provider_label** | **string** |  | [optional] [default to undefined]
**authorization_url** | **string** |  | [default to undefined]
**expires_at** | **string** |  | [default to undefined]

## Example

```typescript
import { MCPConnectorOAuthStartResponse } from 'flowhunt';

const instance: MCPConnectorOAuthStartResponse = {
    auth_request_id,
    connector_id,
    connector_name,
    provider_label,
    authorization_url,
    expires_at,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
