# BacklinkBulkCreateResponse

Created backlinks and per-item bulk failures.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**created** | [**Array&lt;BacklinkSchema&gt;**](BacklinkSchema.md) |  | [optional] [default to undefined]
**failed** | [**Array&lt;BacklinkBulkFailureSchema&gt;**](BacklinkBulkFailureSchema.md) |  | [optional] [default to undefined]

## Example

```typescript
import { BacklinkBulkCreateResponse } from 'flowhunt';

const instance: BacklinkBulkCreateResponse = {
    created,
    failed,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
