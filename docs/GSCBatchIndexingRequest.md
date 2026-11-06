# GSCBatchIndexingRequest

A Google-limited batch of URL indexing requests.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **string** |  | [default to undefined]
**domain_id** | **string** |  | [default to undefined]
**urls** | [**Array&lt;GSCIndexingItem&gt;**](GSCIndexingItem.md) |  | [default to undefined]

## Example

```typescript
import { GSCBatchIndexingRequest } from 'flowhunt';

const instance: GSCBatchIndexingRequest = {
    workspace_id,
    domain_id,
    urls,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
