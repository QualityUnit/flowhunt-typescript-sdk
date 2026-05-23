# ManualSessionClosedResponse

Response from manually firing the SessionClosed trigger.  Mirrors the contract of ``invoke_session_flow``: V3 is async, so this returns immediately with PENDING status and a ``run_id`` the frontend uses to subscribe to streamed events that render the close-session branch output.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**flow_id** | **string** | The flow that was fired | [default to undefined]
**session_id** | **string** | The session that was closed | [default to undefined]
**run_id** | **string** |  | [optional] [default to undefined]
**response_status** | [**FlowSessionStatus**](FlowSessionStatus.md) | Status of the close-session invocation | [default to undefined]
**error_message** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { ManualSessionClosedResponse } from 'flowhunt';

const instance: ManualSessionClosedResponse = {
    flow_id,
    session_id,
    run_id,
    response_status,
    error_message,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
