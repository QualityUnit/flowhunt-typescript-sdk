# ProjectIssueResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** | Issue ID | [default to undefined]
**project_id** | **string** | Project ID | [default to undefined]
**workspace_id** | **string** | Workspace ID | [default to undefined]
**title** | **string** | Issue title | [default to undefined]
**description** | **string** |  | [optional] [default to undefined]
**status** | **string** | Issue status | [default to undefined]
**issue_type** | **string** | Issue type | [optional] [default to 'normal']
**frequency** | **string** |  | [optional] [default to undefined]
**next_run** | **string** |  | [optional] [default to undefined]
**last_run** | **string** |  | [optional] [default to undefined]
**tag_ids** | **Array&lt;string&gt;** | Tag IDs | [optional] [default to undefined]
**comments** | [**Array&lt;ProjectIssueCommentResponse&gt;**](ProjectIssueCommentResponse.md) | Issue comments | [optional] [default to undefined]
**created_at** | **string** | Created at | [default to undefined]
**updated_at** | **string** | Updated at | [default to undefined]
**created_by** | **string** | Created by user ID | [default to undefined]
**run_user_comment_id** | **string** |  | [optional] [default to undefined]
**session_id** | **string** |  | [optional] [default to undefined]
**runner_id** | **string** |  | [optional] [default to undefined]
**preferred_harness** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { ProjectIssueResponse } from 'flowhunt';

const instance: ProjectIssueResponse = {
    id,
    project_id,
    workspace_id,
    title,
    description,
    status,
    issue_type,
    frequency,
    next_run,
    last_run,
    tag_ids,
    comments,
    created_at,
    updated_at,
    created_by,
    run_user_comment_id,
    session_id,
    runner_id,
    preferred_harness,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
