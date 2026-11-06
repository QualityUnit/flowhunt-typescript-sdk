# BingWMTGroupedResponse

A server-filtered and sorted page of grouped Bing metrics.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**freshness** | [**OrganicReportFreshnessResponse**](OrganicReportFreshnessResponse.md) |  | [optional] [default to undefined]
**items** | [**Array&lt;BingWMTGroupedRowResponse&gt;**](BingWMTGroupedRowResponse.md) |  | [default to undefined]
**total** | **number** |  | [default to undefined]
**offset** | **number** |  | [default to undefined]
**limit** | **number** |  | [default to undefined]

## Example

```typescript
import { BingWMTGroupedResponse } from 'flowhunt';

const instance: BingWMTGroupedResponse = {
    freshness,
    items,
    total,
    offset,
    limit,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
