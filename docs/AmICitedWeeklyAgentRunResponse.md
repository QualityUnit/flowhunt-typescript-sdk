# AmICitedWeeklyAgentRunResponse

One agent run; `session_id` is its chat thread once it launched.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**run_id** | **string** |  | [default to undefined]
**status** | **string** |  | [default to undefined]
**started_at** | **string** |  | [optional] [default to undefined]
**session_id** | **string** |  | [optional] [default to undefined]
**finished_at** | **string** |  | [optional] [default to undefined]
**outcome** | **string** |  | [optional] [default to undefined]
**headline** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedWeeklyAgentRunResponse } from 'flowhunt';

const instance: AmICitedWeeklyAgentRunResponse = {
    run_id,
    status,
    started_at,
    session_id,
    finished_at,
    outcome,
    headline,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
