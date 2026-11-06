# PollImprovedPromptRequest

Poll a rewrite started by ``improve_prompt``.  ``agent_id`` re-resolves the agent server-side (so ``current_prompt`` and the faithful-rewrite guard never trust a client-sent value); ``job_id`` is the run id returned by the start call.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**agent_id** | **string** | The agent whose rewrite is being polled | [default to undefined]
**job_id** | **string** | Run id returned by &#x60;improve_prompt&#x60; (its &#x60;job_id&#x60;) | [default to undefined]

## Example

```typescript
import { PollImprovedPromptRequest } from 'flowhunt';

const instance: PollImprovedPromptRequest = {
    agent_id,
    job_id,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
