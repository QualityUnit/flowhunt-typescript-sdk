# NotificationSettingsUpdateRequest

Partial update of a workspace\'s notification settings.  Every field is optional — only fields present in the request body are applied, so a client can flip the unsubscribe toggle without resending the recipient list.  Carries no cadence: how often a digest arrives, and at what hour, is the recipient\'s own preference (``PUT /v2/users/me/settings``). A workspace decides only whether it reports and to whom.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**unsubscribed** | **boolean** |  | [optional] [default to undefined]
**recipient_user_ids** | **Array&lt;string&gt;** |  | [optional] [default to undefined]

## Example

```typescript
import { NotificationSettingsUpdateRequest } from 'flowhunt';

const instance: NotificationSettingsUpdateRequest = {
    unsubscribed,
    recipient_user_ids,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
