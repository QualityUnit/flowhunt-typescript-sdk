# BacklinkListResponse

One page of backlinks and the whole domain\'s aggregate summary.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**backlinks** | [**Array&lt;BacklinkSchema&gt;**](BacklinkSchema.md) |  | [optional] [default to undefined]
**summary** | [**BacklinkSummarySchema**](BacklinkSummarySchema.md) |  | [default to undefined]
**total** | **number** |  | [optional] [default to 0]
**page** | **number** |  | [optional] [default to 1]
**page_size** | **number** |  | [optional] [default to 50]

## Example

```typescript
import { BacklinkListResponse } from 'flowhunt';

const instance: BacklinkListResponse = {
    backlinks,
    summary,
    total,
    page,
    page_size,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
