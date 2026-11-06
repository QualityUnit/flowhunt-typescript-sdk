# AmICitedInboxListResponse

A page of persistent notifications for one domain.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**Array&lt;AmICitedInboxEntryResponse&gt;**](AmICitedInboxEntryResponse.md) |  | [default to undefined]
**total** | **number** |  | [default to undefined]
**page** | **number** |  | [default to undefined]
**page_size** | **number** |  | [default to undefined]

## Example

```typescript
import { AmICitedInboxListResponse } from 'flowhunt';

const instance: AmICitedInboxListResponse = {
    items,
    total,
    page,
    page_size,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
