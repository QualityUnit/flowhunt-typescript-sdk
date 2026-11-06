# PublicStatusPageResponse

Public status-page response.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**title** | **string** |  | [default to undefined]
**overall_status** | **string** |  | [default to undefined]
**monitors** | [**Array&lt;PublicStatusMonitorSchema&gt;**](PublicStatusMonitorSchema.md) |  | [optional] [default to undefined]
**incidents** | [**Array&lt;PublicStatusIncidentSchema&gt;**](PublicStatusIncidentSchema.md) |  | [optional] [default to undefined]

## Example

```typescript
import { PublicStatusPageResponse } from 'flowhunt';

const instance: PublicStatusPageResponse = {
    title,
    overall_status,
    monitors,
    incidents,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
