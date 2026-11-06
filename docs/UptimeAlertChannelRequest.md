# UptimeAlertChannelRequest

Slack or generic-webhook notification channel config.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **string** |  | [default to undefined]
**webhook_url** | **string** |  | [optional] [default to undefined]
**url** | **string** |  | [optional] [default to undefined]
**secret** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { UptimeAlertChannelRequest } from 'flowhunt';

const instance: UptimeAlertChannelRequest = {
    type,
    webhook_url,
    url,
    secret,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
