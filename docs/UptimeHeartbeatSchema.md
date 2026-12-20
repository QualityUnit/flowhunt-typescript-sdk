# UptimeHeartbeatSchema

One heartbeat monitor row shaped for the frontend list views.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**heartbeat_id** | **string** |  | [default to undefined]
**domain_id** | **string** |  | [default to undefined]
**name** | **string** |  | [default to undefined]
**ping_url** | **string** |  | [default to undefined]
**badge_url** | **string** |  | [optional] [default to undefined]
**expected_interval_seconds** | **number** |  | [default to undefined]
**grace_seconds** | **number** |  | [default to undefined]
**enabled** | **boolean** |  | [default to undefined]
**alert_user_ids** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**current_status** | **string** |  | [default to undefined]
**current_incident_id** | **string** |  | [optional] [default to undefined]
**last_ping_at** | **string** |  | [optional] [default to undefined]
**next_due_at** | **string** |  | [optional] [default to undefined]
**created_at** | **string** |  | [default to undefined]
**updated_at** | **string** |  | [default to undefined]

## Example

```typescript
import { UptimeHeartbeatSchema } from 'flowhunt';

const instance: UptimeHeartbeatSchema = {
    heartbeat_id,
    domain_id,
    name,
    ping_url,
    badge_url,
    expected_interval_seconds,
    grace_seconds,
    enabled,
    alert_user_ids,
    current_status,
    current_incident_id,
    last_ping_at,
    next_due_at,
    created_at,
    updated_at,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
