# FlowBatchStopAllResponse

Result of stopping every live row of a batch run.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | **string** |  | [default to undefined]
**failed** | **Array&lt;string&gt;** | IDs of items that failed to process in bulk operations | [optional] [default to undefined]
**stopped_count** | **number** | Rows stopped: pending rows plus running rows reset to pending. 0 means nothing was live and the run status is unchanged. | [default to undefined]

## Example

```typescript
import { FlowBatchStopAllResponse } from 'flowhunt';

const instance: FlowBatchStopAllResponse = {
    status,
    failed,
    stopped_count,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
