# TotalFeedback


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**positive** | **number** | Total positive feedback events | [optional] [default to 0]
**negative** | **number** | Total negative feedback events | [optional] [default to 0]
**error** | **number** | Total error messages | [optional] [default to 0]
**session_count** | **number** | Total sessions created in the range | [optional] [default to 0]
**avg_messages_per_session** | **number** | Average end-user messages per session in the range | [optional] [default to 0.0]
**avg_cost_per_session** | **number** | Average credits spent per session in the range | [optional] [default to 0.0]
**escalated** | **number** | Total sessions escalated to a human | [optional] [default to 0]

## Example

```typescript
import { TotalFeedback } from 'flowhunt';

const instance: TotalFeedback = {
    positive,
    negative,
    error,
    session_count,
    avg_messages_per_session,
    avg_cost_per_session,
    escalated,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
