# MmmSourceConnectionResponse

Sanitized configured source and its persisted import state.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**platform** | **string** |  | [default to undefined]
**label** | **string** |  | [default to undefined]
**sync_state** | [**AmICitedPlatformSyncState**](AmICitedPlatformSyncState.md) |  | [optional] [default to undefined]
**covered_from** | **string** |  | [optional] [default to undefined]
**covered_to** | **string** |  | [optional] [default to undefined]
**pending_from** | **string** |  | [optional] [default to undefined]
**pending_to** | **string** |  | [optional] [default to undefined]
**retained_from** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { MmmSourceConnectionResponse } from 'flowhunt';

const instance: MmmSourceConnectionResponse = {
    platform,
    label,
    sync_state,
    covered_from,
    covered_to,
    pending_from,
    pending_to,
    retained_from,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
