# RunnerPriorityEntryResponse

Read-side mirror of `RunnerPriorityEntry` on the request side — surfaces the (runner_id, harness) tuple shape persisted in the `agent_team_projects.runner_priority` JSONB column.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**runner_id** | **string** | Workspace runner UUID | [default to undefined]
**harness** | **string** | Coding-agent harness (claude_code, cursor, codex, other) | [default to undefined]

## Example

```typescript
import { RunnerPriorityEntryResponse } from 'flowhunt';

const instance: RunnerPriorityEntryResponse = {
    runner_id,
    harness,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
