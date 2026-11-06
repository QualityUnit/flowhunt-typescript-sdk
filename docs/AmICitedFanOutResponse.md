# AmICitedFanOutResponse

Response payload for a prompt\'s stored fan-out queries.  ``generated_at`` is ``None`` when the prompt has no fan-out yet; the UI uses it both as the \"last generated\" timestamp and to drive its empty state.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**prompt_id** | **string** |  | [default to undefined]
**workspace_id** | **string** |  | [default to undefined]
**domain_id** | **string** |  | [default to undefined]
**generated_at** | **string** |  | [optional] [default to undefined]
**count** | **number** |  | [default to undefined]
**queries** | [**Array&lt;AmICitedFanOutQueryItem&gt;**](AmICitedFanOutQueryItem.md) |  | [default to undefined]

## Example

```typescript
import { AmICitedFanOutResponse } from 'flowhunt';

const instance: AmICitedFanOutResponse = {
    prompt_id,
    workspace_id,
    domain_id,
    generated_at,
    count,
    queries,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
