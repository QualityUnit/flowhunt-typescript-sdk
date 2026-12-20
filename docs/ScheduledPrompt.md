# ScheduledPrompt

Public configuration plus the prompt\'s current and latest runs.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**scheduled_prompt_id** | **string** |  | [default to undefined]
**domain_id** | **string** |  | [default to undefined]
**system_key** | **string** |  | [optional] [default to undefined]
**name** | **string** |  | [default to undefined]
**prompt** | **string** |  | [default to undefined]
**prompt_version** | **number** |  | [default to undefined]
**cron_expr** | **string** |  | [default to undefined]
**timezone** | **string** |  | [default to undefined]
**starts_on** | **string** |  | [optional] [default to undefined]
**window_preset** | [**WindowPreset**](WindowPreset.md) |  | [default to undefined]
**model** | **string** |  | [default to undefined]
**email_mode** | [**EmailMode**](EmailMode.md) |  | [default to undefined]
**status** | [**ScheduledPromptStatus**](ScheduledPromptStatus.md) |  | [default to undefined]
**paused_reason** | [**PausedReason**](PausedReason.md) |  | [default to undefined]
**paused_by_user_id** | **string** |  | [default to undefined]
**paused_at** | **string** |  | [default to undefined]
**next_run_at** | **string** |  | [default to undefined]
**last_run_at** | **string** |  | [default to undefined]
**created_by_user_id** | **string** |  | [default to undefined]
**updated_by_user_id** | **string** |  | [default to undefined]
**created_at** | **string** |  | [default to undefined]
**updated_at** | **string** |  | [default to undefined]
**active_run** | [**ScheduledPromptRun**](ScheduledPromptRun.md) |  | [optional] [default to undefined]
**last_run** | [**ScheduledPromptRun**](ScheduledPromptRun.md) |  | [optional] [default to undefined]

## Example

```typescript
import { ScheduledPrompt } from 'flowhunt';

const instance: ScheduledPrompt = {
    scheduled_prompt_id,
    domain_id,
    system_key,
    name,
    prompt,
    prompt_version,
    cron_expr,
    timezone,
    starts_on,
    window_preset,
    model,
    email_mode,
    status,
    paused_reason,
    paused_by_user_id,
    paused_at,
    next_run_at,
    last_run_at,
    created_by_user_id,
    updated_by_user_id,
    created_at,
    updated_at,
    active_run,
    last_run,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
