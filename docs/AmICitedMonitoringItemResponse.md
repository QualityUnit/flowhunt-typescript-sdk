# AmICitedMonitoringItemResponse

Forecast AI-response usage and next run for one monitored prompt.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**prompt_id** | **string** |  | [default to undefined]
**domain_id** | **string** |  | [default to undefined]
**content** | **string** |  | [default to undefined]
**country** | **string** |  | [default to undefined]
**schedule** | [**AmICitedPromptSchedule**](AmICitedPromptSchedule.md) |  | [default to undefined]
**providers** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**effective_providers** | **Array&lt;string&gt;** |  | [default to undefined]
**premium_providers** | **Array&lt;string&gt;** |  | [default to undefined]
**estimated_monthly_responses** | **number** |  | [default to undefined]
**estimated_monthly_premium_responses** | **number** |  | [default to undefined]
**one_time_responses** | **number** |  | [default to undefined]
**one_time_premium_responses** | **number** |  | [default to undefined]
**estimated_period_remaining_responses** | **number** |  | [default to undefined]
**estimated_period_remaining_premium_responses** | **number** |  | [default to undefined]
**next_run_at** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedMonitoringItemResponse } from 'flowhunt';

const instance: AmICitedMonitoringItemResponse = {
    prompt_id,
    domain_id,
    content,
    country,
    schedule,
    providers,
    effective_providers,
    premium_providers,
    estimated_monthly_responses,
    estimated_monthly_premium_responses,
    one_time_responses,
    one_time_premium_responses,
    estimated_period_remaining_responses,
    estimated_period_remaining_premium_responses,
    next_run_at,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
