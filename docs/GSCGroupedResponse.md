# GSCGroupedResponse

A server-filtered and sorted page of grouped GSC metrics.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**freshness** | [**OrganicReportFreshnessResponse**](OrganicReportFreshnessResponse.md) |  | [optional] [default to undefined]
**items** | [**Array&lt;GSCGroupedRowResponse&gt;**](GSCGroupedRowResponse.md) |  | [default to undefined]
**total** | **number** |  | [default to undefined]
**offset** | **number** |  | [default to undefined]
**limit** | **number** |  | [default to undefined]

## Example

```typescript
import { GSCGroupedResponse } from 'flowhunt';

const instance: GSCGroupedResponse = {
    freshness,
    items,
    total,
    offset,
    limit,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
