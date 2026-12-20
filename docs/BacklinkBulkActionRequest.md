# BacklinkBulkActionRequest

One action applied to many backlinks (#11209).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**action** | [**BacklinkBulkAction**](BacklinkBulkAction.md) |  | [default to undefined]
**backlink_ids** | **Array&lt;string&gt;** |  | [default to undefined]
**check_interval_seconds** | **number** |  | [optional] [default to undefined]

## Example

```typescript
import { BacklinkBulkActionRequest } from 'flowhunt';

const instance: BacklinkBulkActionRequest = {
    action,
    backlink_ids,
    check_interval_seconds,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
