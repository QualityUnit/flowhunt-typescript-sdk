# CannibalizationQueriesResponse

One page of cannibalized queries, and how many matched in total.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**platform** | [**WarehousePlatform**](WarehousePlatform.md) |  | [default to undefined]
**date_range** | [**CannibalizationDateRangeResponse**](CannibalizationDateRangeResponse.md) |  | [default to undefined]
**queries** | [**Array&lt;CannibalizationQuerySummaryResponse&gt;**](CannibalizationQuerySummaryResponse.md) |  | [optional] [default to undefined]
**total_queries** | **number** |  | [optional] [default to 0]
**comparison_date_range** | [**CannibalizationDateRangeResponse**](CannibalizationDateRangeResponse.md) |  | [optional] [default to undefined]

## Example

```typescript
import { CannibalizationQueriesResponse } from 'flowhunt';

const instance: CannibalizationQueriesResponse = {
    platform,
    date_range,
    queries,
    total_queries,
    comparison_date_range,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
