# ScheduledPromptCreateRequest

Create one recurring Agent Mode prompt for an AmICited domain.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain_id** | **string** |  | [default to undefined]
**name** | **string** |  | [default to undefined]
**prompt** | **string** |  | [default to undefined]
**cron_expr** | **string** |  | [default to undefined]
**timezone** | **string** |  | [default to undefined]
**starts_on** | **string** |  | [optional] [default to undefined]
**window_preset** | [**WindowPreset**](WindowPreset.md) |  | [optional] [default to undefined]
**model** | **string** |  | [optional] [default to undefined]
**email_mode** | [**EmailMode**](EmailMode.md) |  | [default to undefined]
**status** | **string** |  | [optional] [default to StatusEnum_Active]

## Example

```typescript
import { ScheduledPromptCreateRequest } from 'flowhunt';

const instance: ScheduledPromptCreateRequest = {
    domain_id,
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
