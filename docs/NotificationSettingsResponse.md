# NotificationSettingsResponse

A workspace\'s effective notification settings.  Values are always the *effective* ones: a workspace that never saved settings gets the defaults here rather than nulls, and ``recipient_user_ids`` resolves the never-configured case to the workspace owner.  Carries no cadence — that moved to the recipient, and is served by ``GET /v2/users/me/settings``.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**unsubscribed** | **boolean** |  | [optional] [default to false]
**recipient_user_ids** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**managers** | [**Array&lt;NotificationSettingsManager&gt;**](NotificationSettingsManager.md) |  | [optional] [default to undefined]

## Example

```typescript
import { NotificationSettingsResponse } from 'flowhunt';

const instance: NotificationSettingsResponse = {
    unsubscribed,
    recipient_user_ids,
    managers,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
