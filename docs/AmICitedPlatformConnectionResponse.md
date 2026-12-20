# AmICitedPlatformConnectionResponse

A persisted domain-to-platform resource mapping.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **string** |  | [default to undefined]
**connection_id** | **string** |  | [default to undefined]
**domain_id** | **string** |  | [default to undefined]
**platform** | [**AmICitedPlatform**](AmICitedPlatform.md) |  | [default to undefined]
**integration_id** | **string** |  | [default to undefined]
**account_name** | **string** |  | [optional] [default to undefined]
**external_account_id** | **string** |  | [optional] [default to undefined]
**external_account_ids** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**external_property** | **string** |  | [optional] [default to undefined]
**brand_terms** | **Array&lt;string&gt;** |  | [default to undefined]
**auto_indexing_enabled** | **boolean** |  | [default to undefined]
**created_at** | **string** |  | [default to undefined]
**updated_at** | **string** |  | [default to undefined]

## Example

```typescript
import { AmICitedPlatformConnectionResponse } from 'flowhunt';

const instance: AmICitedPlatformConnectionResponse = {
    workspace_id,
    connection_id,
    domain_id,
    platform,
    integration_id,
    account_name,
    external_account_id,
    external_account_ids,
    external_property,
    brand_terms,
    auto_indexing_enabled,
    created_at,
    updated_at,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
