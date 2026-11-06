# ScheduledPromptUpdateRequest

Apply explicitly supplied mutable fields to a scheduled prompt.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **string** |  | [optional] [default to undefined]
**prompt** | **string** |  | [optional] [default to undefined]
**cron_expr** | **string** |  | [optional] [default to undefined]
**timezone** | **string** |  | [optional] [default to undefined]
**starts_on** | **string** |  | [optional] [default to undefined]
**window_preset** | [**WindowPreset**](WindowPreset.md) |  | [optional] [default to undefined]
**model** | **string** |  | [optional] [default to undefined]
**email_mode** | [**EmailMode**](EmailMode.md) |  | [optional] [default to undefined]
**status** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { ScheduledPromptUpdateRequest } from 'flowhunt';

const instance: ScheduledPromptUpdateRequest = {
    name,
    prompt,
    cron_expr,
    timezone,
    starts_on,
    window_preset,
    model,
    email_mode,
    status,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
