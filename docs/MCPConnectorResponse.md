# MCPConnectorResponse

Response shape — never includes plaintext auth secrets. Only the auth_type is exposed; the presence of a secret is signalled via ``has_credentials``.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **string** |  | [default to undefined]
**connector_id** | **string** |  | [default to undefined]
**name** | **string** |  | [default to undefined]
**url** | **string** |  | [default to undefined]
**transport** | **string** |  | [default to undefined]
**auth_type** | **string** |  | [default to undefined]
**has_credentials** | **boolean** | True if encrypted credentials are stored on this connector | [default to undefined]
**provider_label** | **string** |  | [optional] [default to undefined]
**headers** | **{ [key: string]: string; }** |  | [optional] [default to undefined]
**created_at** | **string** |  | [default to undefined]
**updated_at** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { MCPConnectorResponse } from 'flowhunt';

const instance: MCPConnectorResponse = {
    workspace_id,
    connector_id,
    name,
    url,
    transport,
    auth_type,
    has_credentials,
    provider_label,
    headers,
    created_at,
    updated_at,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
