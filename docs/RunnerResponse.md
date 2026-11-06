# RunnerResponse

Single-runner payload — surfaced to the picker, runners page, and the dispatcher branch.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **string** |  | [default to undefined]
**runner_id** | **string** |  | [default to undefined]
**name** | **string** |  | [default to undefined]
**working_directory** | **string** |  | [default to undefined]
**machine_fingerprint** | **string** |  | [optional] [default to undefined]
**detected_agents** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**status** | **string** |  | [default to undefined]
**last_seen_at** | **string** |  | [optional] [default to undefined]
**created_at** | **string** |  | [default to undefined]
**updated_at** | **string** |  | [default to undefined]
**created_by** | **string** |  | [default to undefined]

## Example

```typescript
import { RunnerResponse } from 'flowhunt';

const instance: RunnerResponse = {
    workspace_id,
    runner_id,
    name,
    working_directory,
    machine_fingerprint,
    detected_agents,
    status,
    last_seen_at,
    created_at,
    updated_at,
    created_by,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
