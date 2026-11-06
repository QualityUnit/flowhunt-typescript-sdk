# UptimeHeartbeatUpdateRequest

Payload for updating a heartbeat monitor.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **string** |  | [optional] [default to undefined]
**expected_interval_seconds** | **number** |  | [optional] [default to undefined]
**grace_seconds** | **number** |  | [optional] [default to undefined]
**enabled** | **boolean** |  | [optional] [default to undefined]
**alert_user_ids** | **Array&lt;string&gt;** |  | [optional] [default to undefined]

## Example

```typescript
import { UptimeHeartbeatUpdateRequest } from 'flowhunt';

const instance: UptimeHeartbeatUpdateRequest = {
    name,
    expected_interval_seconds,
    grace_seconds,
    enabled,
    alert_user_ids,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
