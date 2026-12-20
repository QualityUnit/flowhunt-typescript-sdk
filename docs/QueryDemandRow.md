# QueryDemandRow

Planner demand matched onto one requested query.  ``matched_keyword`` is the keyword Google returned the metrics under, which can be a close variant of the query. Queries that resolve to the same returned keyword share one ``variant_group`` and one demand figure, which must never be summed across them.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**query** | **string** |  | [default to undefined]
**matched_keyword** | **string** |  | [optional] [default to undefined]
**variant_group** | **string** |  | [optional] [default to undefined]
**variant_group_size** | **number** |  | [optional] [default to 0]
**metrics** | [**PlannerKeywordMetrics**](PlannerKeywordMetrics.md) |  | [optional] [default to undefined]
**demand_status** | [**DemandStatus**](DemandStatus.md) |  | [default to undefined]

## Example

```typescript
import { QueryDemandRow } from 'flowhunt';

const instance: QueryDemandRow = {
    query,
    matched_keyword,
    variant_group,
    variant_group_size,
    metrics,
    demand_status,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
