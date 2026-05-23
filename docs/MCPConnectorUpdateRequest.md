# MCPConnectorUpdateRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **string** |  | [optional] [default to undefined]
**url** | **string** |  | [optional] [default to undefined]
**transport** | **string** |  | [optional] [default to undefined]
**auth_type** | **string** |  | [optional] [default to undefined]
**auth_payload** | [**MCPConnectorAuthPayload**](MCPConnectorAuthPayload.md) |  | [optional] [default to undefined]
**headers** | **{ [key: string]: string; }** |  | [optional] [default to undefined]

## Example

```typescript
import { MCPConnectorUpdateRequest } from 'flowhunt';

const instance: MCPConnectorUpdateRequest = {
    name,
    url,
    transport,
    auth_type,
    auth_payload,
    headers,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
