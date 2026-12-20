# PlannerProvenance

Where Planner numbers came from and how old they are.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**source** | **string** |  | [optional] [default to SourceEnum_GoogleAdsKeywordPlanner]
**customer_id** | **string** |  | [default to undefined]
**currency_code** | **string** |  | [optional] [default to undefined]
**fetched_at** | **string** |  | [default to undefined]
**cached** | **boolean** |  | [default to undefined]
**historical_period** | **string** |  | [optional] [default to 'last_12_months']
**targeting** | [**PlannerTargetingEcho**](PlannerTargetingEcho.md) |  | [default to undefined]

## Example

```typescript
import { PlannerProvenance } from 'flowhunt';

const instance: PlannerProvenance = {
    source,
    customer_id,
    currency_code,
    fetched_at,
    cached,
    historical_period,
    targeting,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
