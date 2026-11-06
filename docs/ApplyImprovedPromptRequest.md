# ApplyImprovedPromptRequest

Write a reviewed system prompt back to one agent.  ``prompt_text`` is the text the user actually reviewed, which may differ from the suggestion they were shown, so it is never read from a server-side stash.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**agent_id** | **string** | The agent whose system prompt is rewritten | [default to undefined]
**prompt_text** | **string** | The reviewed system prompt to write to the draft | [default to undefined]

## Example

```typescript
import { ApplyImprovedPromptRequest } from 'flowhunt';

const instance: ApplyImprovedPromptRequest = {
    agent_id,
    prompt_text,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
