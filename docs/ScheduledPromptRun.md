# ScheduledPromptRun

Public result fields for one scheduled-prompt occurrence.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**run_id** | **string** |  | [default to undefined]
**scheduled_prompt_id** | **string** |  | [default to undefined]
**scheduled_prompt_name** | **string** |  | [default to undefined]
**domain_id** | **string** |  | [default to undefined]
**trigger** | [**RunTrigger**](RunTrigger.md) |  | [default to undefined]
**scheduled_for** | **string** |  | [default to undefined]
**status** | [**RunStatus**](RunStatus.md) |  | [default to undefined]
**outcome** | [**RunOutcome**](RunOutcome.md) |  | [default to undefined]
**prompt_version** | **number** |  | [default to undefined]
**window_start** | **string** |  | [default to undefined]
**window_end** | **string** |  | [default to undefined]
**comparison_start** | **string** |  | [default to undefined]
**comparison_end** | **string** |  | [default to undefined]
**session_id** | **string** |  | [default to undefined]
**inbox_entry_id** | **string** |  | [default to undefined]
**headline** | **string** |  | [default to undefined]
**summary** | **string** |  | [default to undefined]
**error** | **string** |  | [default to undefined]
**triggered_by_user_id** | **string** |  | [default to undefined]
**started_at** | **string** |  | [default to undefined]
**finished_at** | **string** |  | [default to undefined]
**created_at** | **string** |  | [default to undefined]

## Example

```typescript
import { ScheduledPromptRun } from 'flowhunt';

const instance: ScheduledPromptRun = {
    run_id,
    scheduled_prompt_id,
    scheduled_prompt_name,
    domain_id,
    trigger,
    scheduled_for,
    status,
    outcome,
    prompt_version,
    window_start,
    window_end,
    comparison_start,
    comparison_end,
    session_id,
    inbox_entry_id,
    headline,
    summary,
    error,
    triggered_by_user_id,
    started_at,
    finished_at,
    created_at,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
