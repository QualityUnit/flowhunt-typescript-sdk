# IntegrationGatewayResponse

Payload returned when a gateway token is successfully resolved.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **string** | Workspace that needs the integration | [default to undefined]
**slug** | **string** | Integration slug to set up | [default to undefined]
**session_id** | **string** | Chat session that triggered the request | [optional] [default to '']

## Example

```typescript
import { IntegrationGatewayResponse } from 'flowhunt';

const instance: IntegrationGatewayResponse = {
    workspace_id,
    slug,
    session_id,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
