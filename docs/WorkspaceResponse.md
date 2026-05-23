# WorkspaceResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **string** | Workspace ID | [default to undefined]
**name** | **string** | Name of the workspace | [default to undefined]
**credit_limit** | **number** |  | [optional] [default to undefined]
**credits_consumed** | **number** |  | [optional] [default to undefined]
**credit_alert_threshold** | **number** |  | [optional] [default to undefined]
**auto_recharge_enabled** | **boolean** | Whether auto-recharge is enabled for this workspace. | [optional] [default to false]
**auto_recharge_threshold** | **number** |  | [optional] [default to undefined]
**auto_recharge_amount** | **number** |  | [optional] [default to undefined]

## Example

```typescript
import { WorkspaceResponse } from 'flowhunt';

const instance: WorkspaceResponse = {
    workspace_id,
    name,
    credit_limit,
    credits_consumed,
    credit_alert_threshold,
    auto_recharge_enabled,
    auto_recharge_threshold,
    auto_recharge_amount,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
