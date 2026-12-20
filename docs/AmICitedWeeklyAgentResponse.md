# AmICitedWeeklyAgentResponse

The domain\'s weekly content-plan agent.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**scheduled_prompt_id** | **string** |  | [default to undefined]
**status** | **string** |  | [default to undefined]
**paused_reason** | **string** |  | [optional] [default to undefined]
**next_run_at** | **string** |  | [optional] [default to undefined]
**last_run_at** | **string** |  | [optional] [default to undefined]
**current_run** | [**AmICitedWeeklyAgentRunResponse**](AmICitedWeeklyAgentRunResponse.md) |  | [optional] [default to undefined]
**last_run** | [**AmICitedWeeklyAgentRunResponse**](AmICitedWeeklyAgentRunResponse.md) |  | [optional] [default to undefined]
**run_quota** | [**AmICitedAgentRunQuotaResponse**](AmICitedAgentRunQuotaResponse.md) |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedWeeklyAgentResponse } from 'flowhunt';

const instance: AmICitedWeeklyAgentResponse = {
    scheduled_prompt_id,
    status,
    paused_reason,
    next_run_at,
    last_run_at,
    current_run,
    last_run,
    run_quota,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
