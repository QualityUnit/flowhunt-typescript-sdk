# WorkspaceOptionResponse

One workspace in the target picker — the switcher\'s fields, nothing more.  Distinct from :class:`WorkspaceQueueSummaryResponse` on purpose: a picker lists every workspace, including ones with an empty queue, so the queue counters would be meaningless here.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **string** |  | [default to undefined]
**workspace_name** | **string** |  | [default to undefined]
**owner_email** | **string** |  | [optional] [default to undefined]
**owner_name** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { WorkspaceOptionResponse } from 'flowhunt';

const instance: WorkspaceOptionResponse = {
    workspace_id,
    workspace_name,
    owner_email,
    owner_name,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
