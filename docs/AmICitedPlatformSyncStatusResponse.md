# AmICitedPlatformSyncStatusResponse

Current import state for one domain platform.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **string** |  | [default to undefined]
**domain_id** | **string** |  | [default to undefined]
**platform** | [**AmICitedPlatform**](AmICitedPlatform.md) |  | [default to undefined]
**state** | [**AmICitedPlatformSyncState**](AmICitedPlatformSyncState.md) |  | [default to undefined]
**eligible_cutoff** | **string** |  | [optional] [default to undefined]
**expected_delay_days** | **number** |  | [optional] [default to undefined]
**published_through** | **string** |  | [optional] [default to undefined]
**last_run_at** | **string** |  | [optional] [default to undefined]
**last_success_at** | **string** |  | [optional] [default to undefined]
**rows_imported_last_run** | **number** |  | [default to undefined]
**covered_from** | **string** |  | [optional] [default to undefined]
**covered_to** | **string** |  | [optional] [default to undefined]
**pending_from** | **string** |  | [optional] [default to undefined]
**pending_to** | **string** |  | [optional] [default to undefined]
**last_error** | **string** |  | [optional] [default to undefined]
**last_note** | **string** |  | [optional] [default to undefined]
**resumes_after_reconnect** | **boolean** |  | [optional] [default to false]
**updated_at** | **string** |  | [default to undefined]

## Example

```typescript
import { AmICitedPlatformSyncStatusResponse } from 'flowhunt';

const instance: AmICitedPlatformSyncStatusResponse = {
    workspace_id,
    domain_id,
    platform,
    state,
    eligible_cutoff,
    expected_delay_days,
    published_through,
    last_run_at,
    last_success_at,
    rows_imported_last_run,
    covered_from,
    covered_to,
    pending_from,
    pending_to,
    last_error,
    last_note,
    resumes_after_reconnect,
    updated_at,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
