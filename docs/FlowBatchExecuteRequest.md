# FlowBatchExecuteRequest

Body for the batch execute endpoint.  Selection precedence (highest first): - ``rerun_statuses`` (when non-empty) — re-run only rows in those statuses. - ``rerun_all`` — re-run all non-running rows (pending/completed/failed). - neither set — run only pending rows.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**rerun_all** | **boolean** | Re-run all non-running rows (pending/completed/failed). | [optional] [default to false]
**rerun_statuses** | [**Array&lt;FlowBatchRowStatus&gt;**](FlowBatchRowStatus.md) |  | [optional] [default to undefined]

## Example

```typescript
import { FlowBatchExecuteRequest } from 'flowhunt';

const instance: FlowBatchExecuteRequest = {
    rerun_all,
    rerun_statuses,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
