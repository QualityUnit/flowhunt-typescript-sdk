# FlowSessionSubagentPromptMetadata

Metadata for the prompt that a supervisor sends to a subagent.  Emitted from ``start_async_task`` when a delegating agent spawns a coworker workflow. Tagged with ``component_name`` = the subagent\'s name and ``run_id`` = the subagent\'s pyworkflow run, so it surfaces in the subagent\'s tab in the UI and in the ``check_async_task`` activity log.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**task** | **string** | The full prompt sent to the subagent. | [default to undefined]
**started_by** | **string** | Name of the agent that initiated this delegation. | [default to undefined]
**target_agent** | **string** | Name of the subagent receiving the task. | [default to undefined]

## Example

```typescript
import { FlowSessionSubagentPromptMetadata } from 'flowhunt';

const instance: FlowSessionSubagentPromptMetadata = {
    task,
    started_by,
    target_agent,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
