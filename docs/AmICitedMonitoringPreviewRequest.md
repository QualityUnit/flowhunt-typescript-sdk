# AmICitedMonitoringPreviewRequest

Advisory forecast request; it never persists or reserves quota.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **string** |  | [default to undefined]
**domain_id** | **string** |  | [optional] [default to undefined]
**proposal** | [**AmICitedMonitoringProposal**](AmICitedMonitoringProposal.md) |  | [default to undefined]
**overrides** | [**AmICitedMonitoringOverrides**](AmICitedMonitoringOverrides.md) |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedMonitoringPreviewRequest } from 'flowhunt';

const instance: AmICitedMonitoringPreviewRequest = {
    workspace_id,
    domain_id,
    proposal,
    overrides,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
