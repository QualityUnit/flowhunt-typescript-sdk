# ImprovePromptFromHistoryRequest

Ask for a prompt rewrite derived from one chat session.  The caller supplies only the annotation: the transcript and the agent\'s current system prompt are resolved server-side from the session.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**annotation** | **string** | What the agent should have done instead | [default to undefined]
**agent_id** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { ImprovePromptFromHistoryRequest } from 'flowhunt';

const instance: ImprovePromptFromHistoryRequest = {
    annotation,
    agent_id,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
