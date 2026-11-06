# RunnerClaimResponse

Payload returned by `POST /v2/runners/{runner_id}/claim` when a task is waiting. When the queue is empty the endpoint returns 204 No Content instead — daemons should treat both as valid (loop, sleep, retry).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**issue_id** | **string** | The issue the runner just claimed. | [default to undefined]
**workspace_id** | **string** |  | [default to undefined]
**project_id** | **string** |  | [default to undefined]
**session_id** | **string** | Flow session id linked to this run. The runner attaches its log and result comments to the same session for a unified timeline. | [default to undefined]
**title** | **string** |  | [default to undefined]
**description** | **string** |  | [optional] [default to undefined]
**user_comment** | **string** |  | [optional] [default to undefined]
**task_input** | **string** | Fully composed &#x60;[TASK MODE]&#x60; prompt the dispatcher built. The runner can pass this verbatim to its coding agent (Claude Code, Cursor, Codex) so the prompt shape is consistent with cloud runs. | [default to undefined]
**preferred_harness** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { RunnerClaimResponse } from 'flowhunt';

const instance: RunnerClaimResponse = {
    issue_id,
    workspace_id,
    project_id,
    session_id,
    title,
    description,
    user_comment,
    task_input,
    preferred_harness,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
