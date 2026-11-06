# AgentPromptCandidate

One agent a session ran, offered to the caller as a choice.  Carries only what the picker needs to label and identify the choice. The agents\' system prompts are deliberately absent so they stay server-side.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**agent_id** | **string** | Flow node id, or agent id for an agent-team project | [default to undefined]
**agent_name** | **string** | Agent name | [default to undefined]

## Example

```typescript
import { AgentPromptCandidate } from 'flowhunt';

const instance: AgentPromptCandidate = {
    agent_id,
    agent_name,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
