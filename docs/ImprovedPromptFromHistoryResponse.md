# ImprovedPromptFromHistoryResponse

A prompt suggestion derived from one chat session.  ``suggested_prompt`` is populated only when exactly one agent was resolved. When the session ran several agents the suggestion is withheld and ``candidates`` carries the choices for the caller to pick from — guessing which prompt to rewrite is never acceptable. An empty ``candidates`` list means the session has no editable system prompt (e.g. a legacy V2 agent).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**candidates** | [**Array&lt;AgentPromptCandidate&gt;**](AgentPromptCandidate.md) | Agents in this session that own an editable prompt | [default to undefined]
**agent_id** | **string** |  | [optional] [default to undefined]
**current_prompt** | **string** |  | [optional] [default to undefined]
**suggested_prompt** | **string** |  | [optional] [default to undefined]
**rationale** | **string** |  | [optional] [default to undefined]
**status** | [**SuggestionStatus**](SuggestionStatus.md) |  | [optional] [default to undefined]
**job_id** | **string** |  | [optional] [default to undefined]
**run_failed** | **boolean** | True when &#x60;status&#x60; is FAILED because the run itself failed or timed out, so retrying is the answer and rewording the annotation is not | [optional] [default to false]

## Example

```typescript
import { ImprovedPromptFromHistoryResponse } from 'flowhunt';

const instance: ImprovedPromptFromHistoryResponse = {
    candidates,
    agent_id,
    current_prompt,
    suggested_prompt,
    rationale,
    status,
    job_id,
    run_failed,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
