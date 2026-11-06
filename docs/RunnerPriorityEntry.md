# RunnerPriorityEntry

One (runner_id, harness) pair in a project\'s ordered runner_priority.  Same runner may appear multiple times in the list with different harnesses (e.g. a laptop with both Claude Code and Codex installed contributes two entries — one per harness — and the project chooses which order to try them in).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**runner_id** | **string** |  | [default to undefined]
**harness** | **string** | RunnerKind value (claude_code, cursor, codex, other). | [default to undefined]

## Example

```typescript
import { RunnerPriorityEntry } from 'flowhunt';

const instance: RunnerPriorityEntry = {
    runner_id,
    harness,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
