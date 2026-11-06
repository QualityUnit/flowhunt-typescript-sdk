# SourceOverviewResponse

Serialize connection state and imported coverage for one source.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**platform** | **string** |  | [default to undefined]
**connected** | **boolean** |  | [default to undefined]
**connection_id** | **string** |  | [optional] [default to undefined]
**sync_state** | **string** |  | [optional] [default to undefined]
**covered_from** | **string** |  | [optional] [default to undefined]
**covered_to** | **string** |  | [optional] [default to undefined]
**pending_from** | **string** |  | [optional] [default to undefined]
**pending_to** | **string** |  | [optional] [default to undefined]
**last_run_at** | **string** |  | [optional] [default to undefined]
**last_success_at** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { SourceOverviewResponse } from 'flowhunt';

const instance: SourceOverviewResponse = {
    platform,
    connected,
    connection_id,
    sync_state,
    covered_from,
    covered_to,
    pending_from,
    pending_to,
    last_run_at,
    last_success_at,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
