# PlannerKeywordMetrics

Google\'s demand estimate for one keyword in one market.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**keyword** | **string** |  | [default to undefined]
**close_variants** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**demand_status** | [**DemandStatus**](DemandStatus.md) |  | [default to undefined]
**avg_monthly_searches** | **number** |  | [optional] [default to undefined]
**monthly_searches** | [**Array&lt;PlannerMonth&gt;**](PlannerMonth.md) |  | [optional] [default to undefined]
**competition** | **string** |  | [optional] [default to undefined]
**competition_index** | **number** |  | [optional] [default to undefined]
**low_top_of_page_bid_micros** | **number** |  | [optional] [default to undefined]
**high_top_of_page_bid_micros** | **number** |  | [optional] [default to undefined]
**average_cpc_micros** | **number** |  | [optional] [default to undefined]

## Example

```typescript
import { PlannerKeywordMetrics } from 'flowhunt';

const instance: PlannerKeywordMetrics = {
    keyword,
    close_variants,
    demand_status,
    avg_monthly_searches,
    monthly_searches,
    competition,
    competition_index,
    low_top_of_page_bid_micros,
    high_top_of_page_bid_micros,
    average_cpc_micros,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
