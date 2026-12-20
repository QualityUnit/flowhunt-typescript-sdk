# AmICitedPlatformConnectionUpsertRequest

Desired external resource mapping for one domain and platform.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**integration_id** | **string** |  | [default to undefined]
**external_account_id** | **string** |  | [optional] [default to undefined]
**external_account_ids** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**external_property** | **string** |  | [optional] [default to undefined]
**brand_terms** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**host_export** | **boolean** |  | [optional] [default to false]

## Example

```typescript
import { AmICitedPlatformConnectionUpsertRequest } from 'flowhunt';

const instance: AmICitedPlatformConnectionUpsertRequest = {
    integration_id,
    external_account_id,
    external_account_ids,
    external_property,
    brand_terms,
    host_export,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
