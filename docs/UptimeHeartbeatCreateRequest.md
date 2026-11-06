# UptimeHeartbeatCreateRequest

Payload for creating a heartbeat monitor.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **string** |  | [default to undefined]
**expected_interval_seconds** | **number** |  | [default to undefined]
**grace_seconds** | **number** |  | [optional] [default to 300]
**alert_user_ids** | **Array&lt;string&gt;** |  | [optional] [default to undefined]

## Example

```typescript
import { UptimeHeartbeatCreateRequest } from 'flowhunt';

const instance: UptimeHeartbeatCreateRequest = {
    name,
    expected_interval_seconds,
    grace_seconds,
    alert_user_ids,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
