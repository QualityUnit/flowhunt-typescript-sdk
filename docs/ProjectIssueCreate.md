# ProjectIssueCreate


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**title** | **string** | Issue title | [default to undefined]
**description** | **string** |  | [optional] [default to undefined]
**status** | **string** |  | [optional] [default to undefined]
**issue_type** | **string** |  | [optional] [default to undefined]
**frequency** | **string** |  | [optional] [default to undefined]
**next_run** | **string** |  | [optional] [default to undefined]
**tag_ids** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**runner_id** | **string** |  | [optional] [default to undefined]
**preferred_harness** | **string** |  | [optional] [default to undefined]
**defer_dispatch** | **boolean** |  | [optional] [default to undefined]

## Example

```typescript
import { ProjectIssueCreate } from 'flowhunt';

const instance: ProjectIssueCreate = {
    title,
    description,
    status,
    issue_type,
    frequency,
    next_run,
    tag_ids,
    runner_id,
    preferred_harness,
    defer_dispatch,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
