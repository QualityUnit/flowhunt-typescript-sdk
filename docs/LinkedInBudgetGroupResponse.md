# LinkedInBudgetGroupResponse

Carry one campaign group\'s current budget and projected runway.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**campaign_id** | **string** |  | [default to undefined]
**campaign_name** | **string** |  | [default to undefined]
**status** | **string** |  | [default to undefined]
**serving_statuses** | **Array&lt;string&gt;** |  | [default to undefined]
**total_budget_micros** | **number** |  | [default to undefined]
**daily_budget_micros** | **number** |  | [default to undefined]
**lifetime_spend_micros** | **number** |  | [default to undefined]
**remaining_budget_micros** | **number** |  | [default to undefined]
**trailing_7d_avg_spend_micros** | **number** |  | [default to undefined]
**runway_days** | **number** |  | [default to undefined]
**run_start** | **string** |  | [default to undefined]
**run_end** | **string** |  | [default to undefined]
**budget_signal** | **string** |  | [default to undefined]

## Example

```typescript
import { LinkedInBudgetGroupResponse } from 'flowhunt';

const instance: LinkedInBudgetGroupResponse = {
    campaign_id,
    campaign_name,
    status,
    serving_statuses,
    total_budget_micros,
    daily_budget_micros,
    lifetime_spend_micros,
    remaining_budget_micros,
    trailing_7d_avg_spend_micros,
    runway_days,
    run_start,
    run_end,
    budget_signal,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
