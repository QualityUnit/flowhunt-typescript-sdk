# LinkedInBudgetCampaignResponse

Carry one campaign\'s current settings, spend, and delivery signal.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**campaign_id** | **string** |  | [default to undefined]
**campaign_name** | **string** |  | [default to undefined]
**group_id** | **string** |  | [default to undefined]
**group_name** | **string** |  | [default to undefined]
**status** | **string** |  | [default to undefined]
**serving_statuses** | **Array&lt;string&gt;** |  | [default to undefined]
**objective_type** | **string** |  | [default to undefined]
**cost_type** | **string** |  | [default to undefined]
**daily_budget_micros** | **number** |  | [default to undefined]
**total_budget_micros** | **number** |  | [default to undefined]
**pacing_strategy** | **string** |  | [default to undefined]
**yesterday_spend_micros** | **number** |  | [default to undefined]
**trailing_7d_avg_spend_micros** | **number** |  | [default to undefined]
**daily_delivery_ratio** | **number** |  | [default to undefined]
**over_delivery** | **string** |  | [default to undefined]
**lifetime_spend_micros** | **number** |  | [default to undefined]
**remaining_budget_micros** | **number** |  | [default to undefined]
**runway_days** | **number** |  | [default to undefined]
**run_start** | **string** |  | [default to undefined]
**run_end** | **string** |  | [default to undefined]

## Example

```typescript
import { LinkedInBudgetCampaignResponse } from 'flowhunt';

const instance: LinkedInBudgetCampaignResponse = {
    campaign_id,
    campaign_name,
    group_id,
    group_name,
    status,
    serving_statuses,
    objective_type,
    cost_type,
    daily_budget_micros,
    total_budget_micros,
    pacing_strategy,
    yesterday_spend_micros,
    trailing_7d_avg_spend_micros,
    daily_delivery_ratio,
    over_delivery,
    lifetime_spend_micros,
    remaining_budget_micros,
    runway_days,
    run_start,
    run_end,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
