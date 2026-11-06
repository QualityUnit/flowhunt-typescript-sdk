# WorkspaceQueueSummaryResponse

One workspace\'s standing in the queue, for the console list.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **string** |  | [default to undefined]
**workspace_name** | **string** |  | [default to undefined]
**owner_email** | **string** |  | [optional] [default to undefined]
**owner_name** | **string** |  | [optional] [default to undefined]
**pending_count** | **number** |  | [optional] [default to 0]
**unsubscribed** | **boolean** |  | [optional] [default to false]
**earliest_next_send_at** | **string** |  | [optional] [default to undefined]
**queued_items** | [**Array&lt;QueuedItemResponse&gt;**](QueuedItemResponse.md) |  | [optional] [default to undefined]

## Example

```typescript
import { WorkspaceQueueSummaryResponse } from 'flowhunt';

const instance: WorkspaceQueueSummaryResponse = {
    workspace_id,
    workspace_name,
    owner_email,
    owner_name,
    pending_count,
    unsubscribed,
    earliest_next_send_at,
    queued_items,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
