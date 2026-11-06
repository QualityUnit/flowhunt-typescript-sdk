# MCPConnectorAuthPayload

Plaintext auth payload — only ever crosses the wire on create/update. Never returned in responses.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**token** | **string** |  | [optional] [default to undefined]
**username** | **string** |  | [optional] [default to undefined]
**password** | **string** |  | [optional] [default to undefined]
**header_name** | **string** |  | [optional] [default to undefined]
**header_value** | **string** |  | [optional] [default to undefined]
**token_url** | **string** |  | [optional] [default to undefined]
**client_id** | **string** |  | [optional] [default to undefined]
**client_secret** | **string** |  | [optional] [default to undefined]
**scope** | **string** |  | [optional] [default to undefined]
**grant_type** | **string** |  | [optional] [default to undefined]
**provider_label** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { MCPConnectorAuthPayload } from 'flowhunt';

const instance: MCPConnectorAuthPayload = {
    token,
    username,
    password,
    header_name,
    header_value,
    token_url,
    client_id,
    client_secret,
    scope,
    grant_type,
    provider_label,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
